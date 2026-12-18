# Branch Service Request Tracking System

A Salesforce CRM application designed to help bank branches register, assign, track, and resolve customer service requests efficiently.

## Project Overview

The **Branch Service Request Tracking System** is a Salesforce-based CRM solution that streamlines the handling of customer service requests at bank branches.

Branch employees can register customer requests, categorize them, set priorities, and track their progress. The system is designed to support structured request management, employee assignment, SLA monitoring, approval workflows, and management visibility.

The main objective is to ensure that every customer request is recorded, assigned to the appropriate employee, monitored, and resolved within the expected time.

## Problem Statement

In many branch environments, customer service requests may be handled through manual registers, spreadsheets, or informal communication. This can lead to:

- Delayed request handling.
- Lack of clear ownership.
- Difficulty tracking request status.
- Missed service deadlines.
- Limited visibility for branch managers.
- Inconsistent customer service records.

This project addresses these challenges by implementing a centralized Salesforce CRM solution.

## Objectives

- Maintain centralized customer service request records.
- Manage multiple bank branches and service categories.
- Assign requests to appropriate branch employees.
- Track request priorities and resolution statuses.
- Monitor Service Level Agreements (SLAs).
- Support approval and escalation processes.
- Provide managers with better visibility into branch operations.
- Maintain request activity and history.

## Key Features

### 1. Customer Management
- Maintain customer information using Salesforce Contacts.
- Associate customer records with service requests.

### 2. Branch Management
- Maintain branch details and contact information.
- Associate employees and service categories with branches.
- Track branch status and branch managers.

### 3. Service Request Management
- Create and maintain customer service requests.
- Record subject, description, priority, branch, customer, and service category.
- Track request status throughout its lifecycle.
- Maintain resolution notes and dates.

### 4. Employee Assignment
- Maintain branch staff assignment records.
- Map employees to branches and service categories.
- Support assignment of requests to eligible employees.

### 5. SLA Monitoring
- Maintain SLA hours for service requests.
- Calculate SLA due dates.
- Identify overdue requests.
- Support escalation of delayed requests.

### 6. Approval Management
- Support approval requirements for critical and exceptional requests.
- Maintain approval status, reason, approver, and approval date.

### 7. Request Activity Tracking
- Maintain a timeline of important request activities.
- Record creation, assignment, status changes, comments, approvals, and escalations.

### 8. Automation
- Screen Flows for guided service request creation.
- Record-Triggered Flows for automating record updates and business processes.
- Validation Rules to enforce data quality.

### 9. Security and Access Control
- Role hierarchy for organizational access.
- Profiles and permission sets for user permissions.
- Field-Level Security.
- Organization-Wide Defaults and sharing rules.

### 10. Reports and Dashboards
- Monitor request volumes and statuses.
- Analyze overdue requests.
- Review employee and branch performance.
- Provide management-level visibility.

## Salesforce Data Model

The project uses standard Salesforce objects and custom objects.

| Object | Type | Purpose |
|---|---|---|
| Contact | Standard | Stores customer details |
| User | Standard | Represents employees and managers |
| Branch | Custom | Stores bank branch information |
| Service Category | Custom | Defines available service types |
| Service Request | Custom | Main customer service request record |
| Branch Service Coverage | Custom | Maps branches to supported service categories |
| Service Request Activity | Custom | Stores request activity history |
| Branch Staff Assignment | Custom | Maps employees to branches and service categories |

### Object Relationships

- Contact → Service Request: Lookup
- Branch → Service Request: Lookup
- Service Category → Service Request: Lookup
- User → Service Request: Lookup for Assigned Employee
- Branch → Branch Service Coverage: Master-Detail
- Service Category → Branch Service Coverage: Master-Detail
- Service Request → Service Request Activity: Master-Detail
- Branch → Branch Staff Assignment: Master-Detail
- User → Branch Staff Assignment: Lookup

## Service Request Lifecycle

A typical service request follows this lifecycle:

1. A branch employee registers a customer request.
2. The request is associated with a customer, branch, and service category.
3. Priority and SLA details are recorded.
4. The request is assigned to an eligible employee.
5. The employee works on the request and updates its status.
6. Critical or exceptional requests can follow an approval process.
7. The employee records resolution notes.
8. The request is resolved and eventually closed.

## Technology Stack

| Technology | Purpose |
|---|---|
| Salesforce CRM | Application platform |
| Salesforce Lightning Experience | User interface |
| Salesforce Flow Builder | Process automation |
| Apex | Server-side business logic |
| Lightning Web Components (LWC) | Custom user interface components |
| SOQL | Salesforce data querying |
| Salesforce CLI | Metadata deployment and development |
| Visual Studio Code | Development environment |
| Git and GitHub | Version control and source management |

## Setup and Installation

### Prerequisites

- Salesforce Developer Edition org or another suitable Salesforce org.
- Salesforce CLI.
- Visual Studio Code.
- Salesforce Extension Pack.
- Git.

### 1. Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
```

### 2. Open the Project

```bash
cd BranchServiceRequestTracking
code .
```

### 3. Authenticate with Salesforce

```bash
sf org login web --alias BranchServiceOrg --instance-url https://login.salesforce.com
```

For a sandbox org, use:

```bash
sf org login web --alias BranchServiceOrg --instance-url https://test.salesforce.com
```

### 4. Deploy Metadata

```bash
sf project deploy start --target-org BranchServiceOrg
```

### 5. Open the Salesforce Org

```bash
sf org open --target-org BranchServiceOrg
```

## Implementation Status

The following table should be updated as development progresses.

| Module | Status |
|---|---|
| Salesforce project setup and authentication | Completed |
| Custom objects and fields | Completed |
| Object relationships | Completed |
| Custom object tabs | Completed |
| Lightning application | Completed |
| Page layouts and record types | Completed |
| Lightning record page and Dynamic Forms | Completed |
| Sample data import | Completed |
| Validation Rules | In Progress |
| Screen Flows | In Progress |
| Record-Triggered Flows | Planned |
| Security configuration | In Progress |
| Approval Processes | Planned |
| Apex Classes and Triggers | Planned |
| Lightning Web Components | Planned |
| Reports and Dashboards | Planned |
| Testing and Documentation | In Progress |

*Update these statuses to reflect the actual deployed and tested implementation.*

## Testing

The application should be tested for:

- Successful service request creation.
- Required field validation.
- Correct branch and category selection.
- Employee assignment.
- SLA due-date calculation.
- Overdue request identification.
- Approval and rejection scenarios.
- Request status transitions.
- User access restrictions.
- Report and dashboard accuracy.

## Future Enhancements

- Customer self-service request submission.
- Email and in-app notifications.
- Advanced employee workload-based assignment.
- Real-time service request analytics.
- Integration with external banking systems.
- Enhanced customer communication and feedback.

## Conclusion

The Branch Service Request Tracking System provides a centralized and structured approach to managing customer service requests across bank branches. By using Salesforce CRM capabilities such as custom objects, relationships, automation, security, Apex, and Lightning Web Components, the project aims to improve request visibility, accountability, and service management efficiency.

## Contributors

**Project:** Branch Service Request Tracking System  
**Domain:** Salesforce CRM  
**Platform:** Salesforce  
**Repository:** `<YOUR_GITHUB_REPOSITORY_URL>`

---

**Note:** This project is developed for academic and demonstration purposes. Sample customer and branch records are fictional.
