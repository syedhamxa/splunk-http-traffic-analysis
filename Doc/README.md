# HTTP Traffic Analysis Using Splunk SIEM

## Overview

This project focuses on monitoring and analyzing HTTP traffic using **Splunk Enterprise**. It involves ingesting sample HTTP log data, writing Search Processing Language (SPL) queries, identifying traffic patterns, and visualizing key HTTP metrics through a Splunk dashboard.

The objective is to develop practical SIEM analysis skills by examining HTTP requests, response status codes, source and destination IP addresses, requested URLs, and unusual request activity.

## Objectives

- Analyze HTTP traffic using Splunk Enterprise.
- Understand HTTP methods and response status codes.
- Identify the most active source and destination IP addresses.
- Analyze frequently requested URLs.
- Identify IP addresses generating excessive HTTP requests.
- Investigate HTTP 404 responses to identify potential scanning or suspicious activity.
- Create a dashboard to visualize HTTP traffic patterns and statistics.
- Develop practical SPL searching and data analysis skills.

## Project Structure

```text
splunk-http-traffic-analysis/
│
├── README.md
│
├── dashboard/
│   └── http-traffic-dashboard.png
│
├── queries/
│   ├── HTTP Methods.spl
│   ├── HTTP Response Status Codes.spl
│   ├── Most HTTP 404 Generated Responses by IPs.spl
│   ├── Top 10 Most Requested URLs.spl
│   ├── Total HTTP Request.spl
│   ├── Unique Source IPs.spl
│   ├── Unique Destination IPs.spl
│   ├── Top IPs Requested Most.spl
│   └── IPs generated more than 100 HTTP requests.spl
│
├── docs/
│   └── README.md
│
└── HTTP Logs/
    └── http.log.gz
```

*Note: Update the filenames in this structure if your actual exported files have different names.*

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Splunk Enterprise | Log ingestion, searching, and analysis |
| Search Processing Language (SPL) | Querying and analyzing HTTP logs |
| HTTP Log Dataset | Sample data for traffic analysis |
| Splunk Dashboard | Visualizing HTTP traffic metrics |
| GitHub | Project documentation and version control |

## Analysis & SPL Queries

The project includes nine SPL queries covering different aspects of HTTP traffic analysis.

| # | Analysis | Description |
|---|---|---|
| 1 | HTTP Methods | Identifies HTTP methods such as GET, POST, PUT, and DELETE. |
| 2 | HTTP Response Status Codes | Analyzes HTTP response codes, including successful and unsuccessful requests. |
| 3 | HTTP 404 Responses by IPs | Identifies source IP addresses generating HTTP 404 responses. |
| 4 | Top 10 Requested URLs | Identifies the most frequently requested URLs. |
| 5 | Total HTTP Requests | Calculates the total number of HTTP requests in the dataset. |
| 6 | Unique Source IPs | Determines the number of distinct source IP addresses. |
| 7 | Unique Destination IPs | Determines the number of distinct destination IP addresses. |
| 8 | Top IPs by HTTP Requests | Identifies source IP addresses generating the highest number of requests. |
| 9 | IPs Generating More Than 100 Requests | Identifies IP addresses exceeding a defined HTTP request threshold. |

## Dashboard Overview

The Splunk dashboard provides a centralized view of HTTP traffic activity and helps interpret the results of the SPL queries.

It includes visualizations covering:

- HTTP methods distribution.
- HTTP response status code distribution.
- Total HTTP requests.
- Unique source IP addresses.
- Unique destination IP addresses.
- Top 10 requested URLs.
- Source IPs generating the most requests.
- IP addresses generating more than 100 requests.
- IP addresses generating HTTP 404 responses.

### Dashboard Preview

![HTTP Traffic Analysis Dashboard](dashboard/http-traffic-dashboard.png)

## Key Security Observations

The analysis supports several practical security monitoring use cases:

**1. Excessive HTTP Requests**

Identifying IP addresses generating unusually high request volumes can help investigate potential automated activity, web scraping, or HTTP flooding.

**2. HTTP 404 Responses**

A high volume of HTTP 404 responses from a single source IP may indicate URL enumeration, directory discovery, or vulnerability scanning activity.

**3. HTTP Method Analysis**

Monitoring HTTP methods can help identify unexpected or potentially risky methods, depending on the application's configuration and intended functionality.

**4. Response Status Code Analysis**

Analyzing response codes helps distinguish successful requests from client-side and server-side errors and provides visibility into abnormal request patterns.

*Note: These indicators require further investigation and do not independently confirm malicious activity.*

## Repository Contents

| Folder | Description |
|---|---|
| `dashboard/` | Contains screenshots of the Splunk HTTP traffic monitoring dashboard. |
| `queries/` | Contains the SPL queries used for HTTP log analysis. |
| `docs/` | Contains project documentation and analysis guidance. |
| `HTTP Logs/` | Contains the sample HTTP log dataset used in this project. |

## Learning Outcomes

Through this project, I gained practical experience in:

- Ingesting and analyzing HTTP log data in Splunk.
- Writing SPL queries using commands such as `stats`, `count`, `dc`, `sort`, `head`, and `where`.
- Analyzing HTTP methods and response status codes.
- Identifying traffic patterns using source and destination IP addresses.
- Investigating unusual request volumes and repeated HTTP errors.
- Building Splunk dashboards for security monitoring.
- Understanding how HTTP log analysis contributes to SOC monitoring and incident investigation.

## Disclaimer

This project was developed for educational and practical learning purposes using a sample HTTP log dataset. The findings are based on the available dataset and should not be considered confirmation of actual security incidents.

## Author

**Syed Muhammad Hamza Farrukh**

BS Computer Science | Iqra University

[GitHub](https://github.com/syedhamxa)
