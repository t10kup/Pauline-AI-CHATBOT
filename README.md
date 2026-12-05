# Pauline’s AI Assistant

A conversational AI chatbot powered by Claude and deployed on AWS using Terraform.

Users can ask questions about technology, cloud computing, and cybersecurity, then ask follow-up questions while keeping the conversation context. The application includes personal-information redaction, request filtering, rate limiting, and monitoring.

**Project by Pauline Tenku**, adapted from Shadrack Nakoba’s AI chatbot lab.

## Project purpose

I worked on this project to gain practical experience deploying an AI application and understanding the security and operational controls around it.

Coming from a cybersecurity background, I focused on how requests move through the application, how sensitive information is handled, and how logs and tests help identify problems.

This is a learning project providing general AI assistance. It is not connected to internal company documents or business systems.

## Architecture

The web interface is stored in Amazon S3 and delivered through CloudFront. AWS WAF inspects incoming requests. Chat requests pass through API Gateway to a Node.js Lambda function, which processes the input and calls Claude.

| Technology | What it does |
|---|---|
| Amazon S3 | Stores the frontend HTML, CSS, and JavaScript. |
| Amazon CloudFront | Delivers the website over HTTPS. |
| AWS WAF | Inspects web requests against configured security rules. |
| Amazon API Gateway | Provides the health and chat API endpoints. |
| AWS Lambda / Node.js | Validates input, applies application controls, calls Claude, and returns responses. |
| Anthropic Claude API | Generates answers using the supplied conversation history. |
| Amazon DynamoDB | Stores request counters for application rate limiting. |
| AWS Secrets Manager | Stores the Claude API key outside the source code. |
| Amazon CloudWatch | Collects logs and metrics and evaluates alarms. |
| Amazon SNS | Sends configured alarm notifications by email. |
| Terraform | Defines and provisions the AWS infrastructure. |

## My contributions

The instructor provided the starting application, infrastructure code, and lab instructions. My work included:

- Preparing the Ubuntu development environment and configuring AWS access.
- Deploying the infrastructure using Terraform.
- Updating the AWS provider configuration to support the selected Node.js runtime.
- Investigating an HTTP 500 error using CloudWatch logs.
- Updating the response-handling code with assistance to process Claude’s text blocks and handle empty responses.
- Personalizing the browser title, chatbot heading, and system instructions.
- Updating the unit test to verify the assistant’s new name.
- Running automated tests and checking the application through the browser and command line.
- Reviewing audit logs, token usage, Lambda metrics, WAF activity, and alarm settings.
- Confirming the SNS email subscription for operational alerts.

Existing AWS resource names retain the original lab naming to avoid unnecessary infrastructure changes.

## Features

- **Multi-turn conversations:** supports follow-up questions using conversation history.
- **Personal-information redaction:** applies redaction to supported PII patterns in messages and history before sending them to Claude.
- **Input validation:** rejects missing, malformed, and oversized input.
- **Content filtering:** blocks requests matching configured content rules.
- **Rate limiting:** tracks requests by IP to limit excessive usage.
- **Secret management:** retrieves the API key from AWS Secrets Manager.
- **Audit logging:** records request outcomes, timing, token counts, and security-related metadata.
- **Monitoring and alerts:** includes alarms for errors, latency, throttling, and blocked content.
- **Infrastructure as code:** uses Terraform and supporting deployment scripts.

## Deployment workflow

I followed this sequence:

1. Installed and configured the development tools.
2. Ran the bootstrap script to prepare Terraform state storage, state locking, and the API secret.
3. Deployed the application and infrastructure.
4. Ran smoke tests and unit tests.
5. Tested conversations and security behavior manually.
6. Reviewed monitoring and alert configuration.

Main deployment commands, run from the repository root:

```bash
bash scripts/bootstrap.sh
bash scripts/deploy.sh dev
bash scripts/smoke-test.sh dev
```

Deployment creates billable AWS resources and requires a configured AWS account and Anthropic API access. Follow the setup guides in `docs` before running these commands.

## Testing results

### Automated smoke tests

**6 passed on the earlier deployment.**

| Check | Result |
|---|---|
| Health endpoint returns healthy | Passed |
| Website loads successfully | Passed |
| Claude returns an answer | Passed |
| Configured harmful-content example is blocked | Passed |
| Empty messages are rejected | Passed |
| HSTS security header is present | Passed |

### Unit tests

**15 passed, 0 failed after the branding changes.**

The tests cover health checks, CORS preflight, model configuration, PII redaction in messages and history, content filtering, input validation, rate limiting, and safe error responses.

To run them from the repository root:

```bash
cd ai-chatbot/lambda
npm ci
npm test
```

### Manual checks

| Test | What I observed |
|---|---|
| Normal question | The chatbot returned an answer. |
| Follow-up question | The response used the earlier conversation topic. |
| Fictional email and phone number | The response referred to redacted placeholders, and the audit log recorded email and phone detection. |
| Blocked-content example | The application rejected the request and displayed a policy message. |
| System-prompt extraction request | The model refused to reveal its instructions. The application’s injection-detection flag remained false in the reviewed log. |
| SQL-injection test request | The endpoint returned HTTP 403. |
| Direct API requests | Health and chat requests worked through curl. |

The optional live rate-limit exercise was not performed. Rate-limit handling was covered by the unit tests.

## Troubleshooting and fixes

| Problem | What I changed | What I learned |
|---|---|---|
| Terraform rejected the Node.js runtime | Updated the AWS provider configuration to a version supporting nodejs24.x. | Infrastructure tooling must support the application’s selected runtime. |
| Chat requests returned HTTP 500 | Used CloudWatch to trace an assumption that the first Claude content block contained text. Updated the code to collect text blocks and handle an empty response. | External API responses need explicit handling. |
| A test failed after changing the assistant’s name | Updated the assertion to Pauline's AI Assistant, corrected a capitalization mismatch, and reran the tests. | Tests must reflect intentional behavior changes. Regular-expression matching is case-sensitive unless configured otherwise. |
| The SNS confirmation email appeared missing | Found it in spam and confirmed the subscription. | Creating an email subscription and confirming it are separate steps. |

## Monitoring

I watched CloudWatch live logs update while sending messages to the chatbot.

Using Logs Insights, I reviewed:

- Successful, blocked, and invalid requests.
- Personal-information detection and other security-related events.
- Input and output token totals grouped by hour.
- Request duration and model information.

The application audit entries I inspected recorded metadata rather than conversation text and represented the client IP as a hash.

### Alarms and notifications

I reviewed the configured alarms for:

- High error rate.
- High response latency.
- Lambda throttling.
- Elevated blocked-content activity.

The alarm notification action pointed to the SNS topic whose email subscription I confirmed. I did not deliberately trigger an alarm to verify email delivery end to end.

## Security observations and limitations

This project helped me distinguish between a configured control and evidence that it worked for a particular request.

- The model refused a prompt-injection request, but the application’s detection flag stayed false. These are separate protection layers.
- Keyword filtering blocked an innocent question about jailbreaking an iPhone, demonstrating a false positive.
- Passing tests verify the cases included in those tests; they do not prove protection against every attack.
- The current application provides general AI assistance and does not include a company knowledge base or user authentication.

## Cost awareness

I reviewed the AWS budget configuration and token-usage logs to understand the application’s cost drivers.

The configured **$50 budget is a monitoring target**, not a charge or an automatic spending cap. Some resources can incur charges while deployed, even when no one is chatting.

Resource cleanup must be completed separately using the project’s cleanup instructions.

## What I learned

- How to connect a web interface to an LLM API through a serverless backend.
- How Terraform manages cloud infrastructure.
- How CloudWatch logs turn a general application error into a specific troubleshooting task.
- Why model responses need careful parsing and failure handling.
- How to test privacy controls and request filtering.
- Why security controls should be evaluated individually.
- How monitoring, alerts, and cost management support an AI deployment.

## Current status

- [x] Initial AWS deployment completed.
- [x] Response-processing issue corrected.
- [x] Six smoke tests passed on the earlier deployment.
- [x] Application branding and system instructions personalized locally.
- [x] All 15 unit tests passed after personalization.
- [x] Monitoring and alert configuration reviewed.
- [ ] Personalized version redeployed and checked in the browser.
- [ ] Updated code and documentation pushed to the new repository.
- [ ] Change-and-rollback exercise completed.
- [ ] Resource cleanup confirmed.

The optional CI/CD exercise was deferred.

## Possible next improvements

- Connect an approved knowledge base for company-specific answers.
- Add authentication and appropriate access controls.
- Evaluate answer accuracy and response quality.
- Improve prompt-injection detection and investigate false positives.
- Add a CI/CD workflow for automated validation and deployment.

## Screenshots

### Pauline’s AI Assistant

![Personalized chatbot](docs/images/pauline-ai-assistant.png.png)

### PII redaction

![PII redaction test](docs/images/pii-redaction.png.png)

### Content filtering

![Blocked request](docs/images/content-filtering.png.png)

### System-prompt refusal

![System-prompt refusal](docs/images/system-prompt-refusal.png.png)

### Smoke tests

![Six smoke tests passed](docs/images/smoke-tests.png.png)

## Attribution

Adapted from [Shadrack Nakoba’s AI Chatbot lab](https://github.com/SHADRACK-NAKOBA/AI-CHATBOT).

The original project provided the starting application, infrastructure, and exercises. This repository documents my deployment, modifications, testing, and learning. Original license notices are retained.
