# Penetration Testing Project - Mediroza General Hospital

## Overview
This repository contains documentation and methodology for a simulated black-box penetration test conducted on the **Mediroza General Hospital** environment.

## Project Scope & Objectives
- **Target:** `https://medirozahospital.com`
- **Type:** Black-box Vulnerability Assessment & Penetration Test
- **Goal:** Identify entry points, analyze authentication mechanics, discover data exposure risks, and produce a professional remediation report.

## Key Assessment Phases
1. **Reconnaissance & Directory Mapping:** Identified exposed directories and mapped accessible web application endpoints.
2. **Data Exposure Analysis:** Discovered sensitive legacy database configuration and backup files leading to internal data exposures.
3. **Documentation & Reporting:** Structured findings into a comprehensive executive report detailing risk metrics, proof of concepts, and patch recommendations.

## Remediation Recommendations
- Enforce strict server access controls to prevent directory listing.
- Store database backups in isolated, encrypted offsite storage rather than public web roots.
- Implement rate limiting and generic error messages across authentication portals to prevent user enumeration.

---
*Disclaimer: This project was conducted entirely within a controlled educational lab environment with explicit authorization.*
