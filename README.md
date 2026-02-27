# Email Campaign service : 

## 1. What is a email campaign service ?

An email campaign service is a system that sends emails to many users in a controlled, reliable, and trackable way.

It is not a typical "loop over usres and send mail" service but

It:
- Schedule emails
- Send to thousands or millions of users
- Control rate limits
- Retry failures
- Track success and failures
- Provide metrics
- Handle crashes safely

## SAAS model : 

It can be a SAAS product : 

We send  : 
- A marketing email to 100,000 users
- A password reset email
- A weekly newsletter
- A product update notification


## 3. Model : 

### 1. Campaign Creator : 

Someone creates a campaign, with email content, target audience, scheduled time and other required thing.


### 2. Scheduler

Decide when to start

### 3. Task Producer

Break campaign into small task, instead of creating 1 million tasks it breaks it into chunks. 


### 4. Message Queue

- stores jobs safely as workers can crash
- we need retry
- need buffering
- need backpressure

### 5. Worker Pool : 

Workers pull tasks and send emails

They must be :
- stateless
- replaceable
- horizontally scallable


### 6. Retry + Tracking

- Failure handling
- Maintain Dead Letter Queue
