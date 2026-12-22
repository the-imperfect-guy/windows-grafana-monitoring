# Windows Host Monitoring & Automated Alerting (Grafana Cloud)

A hands-on infrastructure monitoring and alerting mini-project built on a low-spec Windows 10 laptop (`DESKTOP-V1398QC`, 4 GB RAM) using **Grafana Cloud**, **Prometheus**, and **email alerting** to simulate real-world Application Support monitoring workflows.

## Architecture

`Windows Host (DESKTOP-V1398QC)` → `Grafana Cloud Prometheus (grafanacloud-yellowblackberry1752-prom)` → `Grafana Alert Rule (1m evaluation)` → `Email Contact Point (App-Support-Email)`

## Environment & Stack

* **Monitored Host:** `DESKTOP-V1398QC` (Windows 10 Home Single Language, build `10.0.19045`, 4 GB RAM, 146 GiB Disk C:)
* **Monitoring Platform:** Grafana Cloud (`Integration - Windows Exporter`)
* **Data Source:** Prometheus (`grafanacloud-yellowblackberry1752-prom`)
* **Alert Rule:** `High CPU - Windows Host` (folder: `Integration - Windows Exporter`, group: `1m-eval`)
* **Notification Channel:** Email (`App-Support-Email`)

## Alert Configuration

* **Metric Evaluated:** Windows host CPU utilization (`integrations/windows_exporter`)
* **Evaluation Interval:** `1m`
* **Test Threshold:** `>40%` (temporarily lowered during testing to reliably reproduce and verify `Normal → Firing → Resolved` states, then tuned to `>70%` with a `2m` pending period to reduce alert noise)
* **Alert Summary:** `High CPU usage(>40%) detected on Windows Host DESKTOP-V1398QC`
* **Alert Description:** `CPU utilization crossed the 40% threshold. Check Task Manager for runaway processes or recent workload spikes.`

## Proof of Implementation

### 1. Live Windows Overview Dashboard
Live CPU metrics streaming from `DESKTOP-V1398QC` with vertical alert-state markers tracking threshold crossings and recovery.

![Windows Overview Dashboard](dashboard-overview.png)

### 2. Alert Rule States (`1m-eval`)
**Firing state (`>40%` threshold):**

![Firing Alert Rule](firingalert.png)

**Resolved / Normal state (`>40%` threshold):**

![Resolved Alert Rule](resolvedalert.png)

### 3. Email Notifications (`App-Support-Email`)
**Firing alert email** (showing `Values: A=51.76... B=1` and host labels):

![Firing Email Alert](email-firing.png)

**Recovery notification email** (`[FIRING:1, RESOLVED:1]`):

![Resolved Email Alert](email-resolved.png)

## Troubleshooting & Key Takeaways

* **Deprecated Pre-built Metric Names (`No data` panels):** A few default overview panels (`Uptime`, `CPU count`, `Memory total`, `Pagefile size`) showed `No data` due to deprecated `windows_exporter` metric names (such as `windows_cs_physical_memory_bytes`).
* **Alert Evaluation Timing vs. Short Spikes:** Brief CPU spikes between Grafana's 1-minute evaluation intervals can be missed unless the load persists across the evaluation window.
* **Memory Bottlenecks on 4 GB RAM:** Observed how heavy page-file swapping during multitasking caps effective CPU utilization well below 100%, reinforcing why monitoring thresholds should be tuned to real host baselines rather than arbitrary defaults.
* **UI State Caching:** Grafana's Alert rules UI can briefly display a cached `Firing` state even after backend evaluation has cleared the alert and sent the `Resolved` email; refreshing the page updates the live badge.
