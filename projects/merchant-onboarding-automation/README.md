# Merchant Onboarding Workflow Automation System

**Project Category:** Business Process Automation  
**Industry:** Fintech Operations  
**Project Status:** Completed and Tested  
**Created by:** Precious Ugwu

---

## 1. Project Overview

The Merchant Onboarding Workflow Automation System is an independent business process automation project designed to simplify merchant application collection, application tracking, document-status classification, and operational email notifications.

The system integrates Google Forms, Google Sheets, Make, and Gmail to create an automated merchant onboarding workflow.

The project demonstrates how technology can reduce repetitive administrative tasks, improve operational visibility, and streamline business processes.

## 2. Business Problem

Merchant onboarding involves several repetitive operational activities, including:

- Collecting merchant information.
- Recording application submissions.
- Tracking documentation status.
- Identifying incomplete applications.
- Communicating outstanding requirements.
- Notifying operations teams about applications awaiting review.

When these activities are managed manually, they can create administrative overhead, inconsistent tracking, and processing delays.

## 3. Project Objectives

The project was developed to:

- Digitize merchant application collection.
- Centralize merchant application records.
- Automatically classify document-submission status.
- Track onboarding application progress.
- Trigger email notifications based on application status.
- Provide operational performance insights through a dashboard.

## 4. Tools and Technologies

| Tool | Purpose |
|---|---|
| Google Forms | Merchant application data collection |
| Google Sheets | Application database and tracking |
| Google Sheets Formulas | Automated classification and calculations |
| Make | Workflow automation and conditional routing |
| Gmail | Automated email notifications |

## 5. System Architecture

The workflow follows this structure:

Merchant Application Form  
↓  
Google Sheets – Form Responses  
↓  
Onboarding Dashboard  
↓  
Make – Watch New Rows  
↓  
Router – Conditional Classification  
↓  
Gmail – Automated Email Notifications

The Router separates applications into two conditional paths.

### Path 1: Incomplete Applications

When a merchant indicates that required documents have not all been submitted:

- The application is classified as Incomplete.
- The application status becomes Pending Documents.
- The next action is set to Request Missing Documents.
- An email notification is triggered.

### Path 2: Complete Applications

When a merchant indicates that all required documents have been submitted:

- The application is classified as Complete.
- The application status becomes Ready for Review.
- The next action is set to Verify Merchant Information.
- An email notification is sent to the designated operations inbox.

## 6. Implementation

### A. Merchant Application Collection

Created a Google Form to collect:

- Business name
- Merchant's full name
- Email address
- Phone number
- Business registration number
- Business type
- Business address
- Application date
- Document-submission status

### B. Automated Application Tracking

Connected Google Forms to Google Sheets.

Created an onboarding dashboard that automatically displays:

- Merchant name
- Application date
- Document status
- Application status
- Recommended next action

Spreadsheet formulas automatically classify applications as:

- Complete
- Incomplete
- Ready for Review
- Pending Documents

### C. Workflow Automation Using Make

Configured a Make scenario using:

- Google Sheets – Watch New Rows
- Router
- Conditional route filters
- Gmail – Send an Email

The automation monitors new spreadsheet submissions and directs applications through the appropriate notification route.

The scenario is configured to check for new submissions every 15 minutes.

### D. Automated Email Notifications

Two email notification workflows were configured and tested.

**Incomplete Application Notification**

Triggers an email requesting outstanding documentation when an application is submitted with documents marked as incomplete.

**Complete Application Notification**

Triggers an email notifying the designated operations inbox when an application is submitted with all required documents marked as complete.

## 7. Operations Performance Dashboard

Created a separate Operations Performance Dashboard in Google Sheets.

The dashboard monitors:

- Total applications
- Complete applications
- Incomplete applications
- Applications ready for review
- Applications pending documentation
- Application completion rate

Two visualizations were created:

1. **Application Completion Status:** A doughnut chart comparing complete and incomplete applications.
2. **Application Review Status:** A column chart comparing applications ready for review against applications pending documents.

The dashboard updates its calculations as new applications are recorded.

## 8. Testing and Results

The automation was tested using fictional merchant applications.

Both conditional notification routes were successfully tested.

| Test Scenario | Expected Result | Test Outcome |
|---|---|---|
| Documents marked No | Incomplete application email notification | Successful |
| Documents marked Yes | Complete application email notification | Successful |

The Operations Performance Dashboard also successfully calculated application totals and completion rates from the test records.

### Sample Dashboard Results

At the time of testing, the dashboard displayed:

| Performance Indicator | Result |
|---|---:|
| Total Applications | 4 |
| Complete Applications | 1 |
| Incomplete Applications | 3 |
| Ready for Review | 1 |
| Pending Documents | 3 |
| Completion Rate | 25% |

These figures represent fictional test applications and are not actual business performance results.

## 9. Key Skills Demonstrated

This project provided practical experience in:

- Business process automation
- Workflow design
- Conditional logic and routing
- Spreadsheet automation
- Google Sheets formulas
- Operational reporting
- Performance monitoring
- Automated email notifications
- Process improvement
- Workflow testing

## 10. Future Improvements

Potential enhancements include:

- Automated follow-up reminders.
- Duplicate application detection.
- More detailed application status tracking.
- Merchant onboarding turnaround-time analysis.
- Integration with additional business systems.
- Improved notification tracking.
- Independent verification of submitted documents.

## 11. Project Notes

This is an independent portfolio demonstration built using fictional merchant information.

Document status is based on the applicant's response in the Google Form. The system does not independently verify uploaded documents or approve merchant applications.

Email notifications were tested using designated test inboxes. The project demonstrates a functional prototype and is not presented as a live production fintech onboarding system.
