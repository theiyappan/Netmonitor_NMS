# Netmonitor NMS

A full-stack network monitoring system. It finds SNMP devices on your network, polls their interfaces, and shows traffic, topology and alerts in a web dashboard.

## Features

- **Auto-discovery.** Scans a subnet in CIDR notation and adds the SNMP devices it finds.
- **Live dashboard.** Shows device health and traffic for every interface.
- **Traffic history.** Charts receive and transmit rates over selectable time ranges.
- **Topology view.** Shows devices in an interactive diagram, with demo data for trying larger layouts without hardware.
- **Alerts.** Detects unreachable devices, high utilization and high error rates, and sends email notifications. Thresholds can be set for each device.
- **Data retention.** A nightly job rolls raw metrics into hourly and daily averages.
- **Event log and PDF reports** for each device.

## Architecture

```mermaid
flowchart LR
    D[Network devices] -- SNMP --> B[Spring Boot backend]
    B --> C[(Cassandra: metrics)]
    B --> M[(MySQL: devices, alerts, logs)]
    B -- SMTP --> E[Email alerts]
    F[React dashboard] -- REST --> B
```

| Layer | Technology |
| --- | --- |
| Backend | Java 17, Spring Boot 3.2, SNMP4J |
| Frontend | React 19, Recharts, React Flow |
| Time-series metrics | Apache Cassandra |
| Devices, alerts and logs | MySQL |

## Getting started

### Requirements

- JDK 17 or later, and Maven
- Node.js 18 or later
- MySQL 8
- Apache Cassandra 4 or later, on `127.0.0.1:9042`
- At least one SNMP-enabled device, or a local agent such as Net-SNMP

### 1. Clone the repository

```sh
git clone https://github.com/theiyappan/Netmonitor_NMS.git
cd Netmonitor_NMS
```

### 2. Create the Cassandra tables

MySQL tables are created automatically, but Cassandra tables are not. Run this once in `cqlsh`:

<details>
<summary>Cassandra schema</summary>

```sql
CREATE KEYSPACE IF NOT EXISTS new_app
  WITH replication = {'class': 'SimpleStrategy', 'replication_factor': 1};

CREATE TABLE IF NOT EXISTS new_app.interface_metrics (
  system_name text,
  snap_time timestamp,
  interface_index int,
  interface_name text,
  interface_type text,
  status text,
  speed_bps bigint,
  mac_address text,
  rx_bytes bigint,
  tx_bytes bigint,
  total_bytes bigint,
  rx_bits_per_sec double,
  tx_bits_per_sec double,
  total_bits_per_sec double,
  rx_percent double,
  tx_percent double,
  rx_packets bigint,
  tx_packets bigint,
  rx_packets_per_sec double,
  tx_packets_per_sec double,
  in_errors bigint,
  out_errors bigint,
  in_discards bigint,
  out_discards bigint,
  error_rate_percent double,
  PRIMARY KEY (system_name, snap_time, interface_index)
) WITH CLUSTERING ORDER BY (snap_time DESC, interface_index ASC);

CREATE TABLE IF NOT EXISTS new_app.interface_metrics_hourly (
  system_name text,
  hour_bucket timestamp,
  interface_index int,
  interface_name text,
  interface_type text,
  speed_bps bigint,
  avg_rx_bps double,
  max_rx_bps double,
  min_rx_bps double,
  avg_tx_bps double,
  max_tx_bps double,
  min_tx_bps double,
  avg_rx_percent double,
  avg_tx_percent double,
  total_rx_bytes bigint,
  total_tx_bytes bigint,
  total_total_bytes bigint,
  avg_rx_pps double,
  avg_tx_pps double,
  total_in_errors bigint,
  total_out_errors bigint,
  total_in_discards bigint,
  total_out_discards bigint,
  avg_error_rate_percent double,
  total_iterations int,
  PRIMARY KEY (system_name, hour_bucket, interface_index)
);

CREATE TABLE IF NOT EXISTS new_app.interface_metrics_daily (
  system_name text,
  day_bucket timestamp,
  interface_index int,
  interface_name text,
  interface_type text,
  speed_bps bigint,
  avg_rx_bps double,
  max_rx_bps double,
  avg_tx_bps double,
  max_tx_bps double,
  avg_rx_percent double,
  avg_tx_percent double,
  total_rx_bytes bigint,
  total_tx_bytes bigint,
  total_total_bytes bigint,
  avg_rx_pps double,
  avg_tx_pps double,
  total_in_errors bigint,
  total_out_errors bigint,
  total_in_discards bigint,
  total_out_discards bigint,
  avg_error_rate_percent double,
  total_scans int,
  PRIMARY KEY (system_name, day_bucket, interface_index)
);
```

</details>

### 3. Set the passwords

The backend reads its passwords from environment variables. Never write them into `application.yml`.

| Variable | Required | Purpose |
| --- | --- | --- |
| `MYSQL_PASSWORD` | Yes | Password for the MySQL user in `application.yml`. The backend won't start without it. |
| `MAIL_PASSWORD` | For email alerts | Gmail [app password](https://myaccount.google.com/apppasswords) for the sending account, without spaces. If it isn't set, the backend runs but alert emails fail. |

Set them in the same terminal you start the backend from:

```sh
# macOS / Linux
export MYSQL_PASSWORD='your-mysql-password'
export MAIL_PASSWORD='your-gmail-app-password'
```

```powershell
# Windows PowerShell
$env:MYSQL_PASSWORD = 'your-mysql-password'
$env:MAIL_PASSWORD = 'your-gmail-app-password'
```

### 4. Start the backend

```sh
cd backend
mvn spring-boot:run
```

The API runs on `http://localhost:8080`.

### 5. Start the dashboard

In a second terminal:

```sh
cd frontend
npm install
npm start
```

Open `http://localhost:3000`, then scan your subnet to add devices.

## Configuration

These settings are in `backend/src/main/resources/application.yml`:

| Setting | Default | Purpose |
| --- | --- | --- |
| `snmp.community` | `public` | SNMP community string |
| `snmp.scan-interval` | `300000` | Time between scans, in milliseconds |
| `alerting.recipient-email` | | Address that receives alerts. Change it to your own. |
| `spring.mail.username` | | Gmail account that sends alerts. The sender address is also set in `AlertingService.java`. |

The Cassandra address and keyspace are set in `CassandraConfig.java`.

## Main API endpoints

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/api/dashboard/devices` | List devices |
| `POST` | `/api/dashboard/discovery?cidr=192.168.1.0/24` | Scan a subnet |
| `GET` | `/api/dashboard/{systemName}` | Dashboard data for a device |
| `POST` | `/api/dashboard/{systemName}/scan` | Scan a device now |
| `PUT` | `/api/dashboard/{systemName}/settings` | Update alert thresholds |
| `GET` | `/api/metrics/{systemName}/history?hours=6` | Raw metrics |
| `GET` | `/api/reports/{systemName}/export` | Download a PDF report |

## Project structure

```text
backend/src/main/java/com/network/snmp/
├── controller/    REST endpoints
├── service/       Discovery, polling, alerting, archiving and reports
├── repository/    Cassandra and MySQL access
├── model/         Devices, metrics and alerts
└── config/        Cassandra connection
frontend/src/
├── App.js         Device list and navigation
└── components/    Dashboard, interface charts and network map
```

## Limitations and roadmap

- The API has no authentication, so run it only on a trusted network. Role-based access is planned.
- Windows Server monitoring through WMI
- A separate polling service for larger networks
