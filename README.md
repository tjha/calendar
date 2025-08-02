# Calendar Application

Features:
* Login page
* Personalized calendar page (how far into the future??)
* Create an event 
  * Drag and cover time
  * Click button and fill form
  * Invite others (via email)
* Sync with preferred time zone
* Scale from 1 --> 100s to 1000s to millions+ users
* Personalized desktop app
* Mobile app
* Sync from Google Calendar and/or Notion
* Personal assistant LLM to create multiple meetings
  * Make this a voice assistant
* Create a meeting that can be recurring
* Notifications (browser, phone, email, etc.) 
* Delete user
* Additional customization options
* Tiny window to show upcomming meetings
* Adding multiple accounts to a single calendar
* Shared calendar. Creating an event is shared with everyone in the group.

How to make it easy to use:
* Simple designs
* Minimal buttons
* Customizations to change 


Questions:
1. Are we limited by the length of future for which we want data?
2. Can we just store in a replicated data store with unix timestamp? Is there a
   limit we're dealing with? (just use 64 bit Integer)
3. Are there actions you can take when you get a notification? 
4. Do we need a tiny window to see week view?
5. How should resizing work?


Simple Prototype Design:
1. Simple React app that can be run locally.
2. FastAPI backend
3. Storage in local Postgres server

On the cloud V1:
1. React assets stored in S3 files made available through CloudFront
2. Route53 configured DNS
3. VPC to ECS-based service (scaled with number of instance # and size and number of containers)
4. Load Balance through ALB (application-level) as reverse proxy into VPC
5. Amazon RDS hosting Postgresql relational database (lower cost and easier queries for v1 - postgres rds)

Scaling Up to 1M active users:
5. DDB to store distributed and replicated data store (scalable NOSQL solution)

Data Models DDB:
* User Table
  * PK: 
