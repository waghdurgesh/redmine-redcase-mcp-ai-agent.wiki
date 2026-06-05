Welcome to the redmine-redcase-mcp-ai-agent wiki!

# AI-Powered Redcase Testcase Automation using Continue + MCP + Python Agent

Create Redcase test cases in Redmine directly from AI-generated test scenarios using the Model Context Protocol (MCP).

Redcase MCP bridges the gap between requirement analysis and test management by allowing AI assistants to generate high-quality QA test cases and automatically create them inside Redmine + Redcase.

## Overview

Devlopers & QA teams often spend significant time manually:

- Reading requirements
- Analyzing bug reports
- Reviewing feature discussions
- Writing test cases
- Creating Redcase entries in Redmine

Redcase MCP automates this workflow.

Using MCP-enabled AI assistants (such as Continue), users can:

1. Provide code, requirements, user stories, bugs, or specifications
2. Generate structured QA test cases
3. Review and refine them
4. Create Redcase test cases directly in Redmine

---

## Problem Statement

Traditional testcase creation typically involves:

```text
Requirement
    ↓
Manual Analysis
    ↓
Manual Testcase Writing
    ↓
Manual Redmine Entry
    ↓
Execution
```

This process is:

- Time-consuming
- Repetitive
- Error-prone
- Difficult to scale

Redcase MCP streamlines the process:

```text
Requirement
    ↓
AI Analysis
    ↓
AI Testcase Generation
    ↓
User Review
    ↓
Automatic Redcase Creation
```

---

## What This Project Does

This MCP server:

- Authenticates with Redmine
- Creates Redcase test cases
- Supports bulk testcase creation
- Converts AI-generated test scenarios into Redcase-compatible payloads
- Integrates with Continue and other MCP clients

---

## Key Features

### AI-Powered Test Case Generation

Generate test cases from:

- User stories
- Requirements
- Bug reports
- Feature requests
- Technical specifications
- Workflow descriptions
- API documentation

---

### Redmine + Redcase Integration

Automatically creates:

- Test case issues
- Preconditions
- Test steps
- Expected results
- Priorities

---

### Bulk Creation

Create multiple test cases in a single request.

---

## Architecture

```text
+---------------------+
|     User Prompt     |
+----------+----------+
           |
           v
+---------------------+
| AI Test Generation  |
+----------+----------+
           |
           v
+---------------------+
| Continue Prompt     |
+----------+----------+
           |
           v
+---------------------+
|    MCP Tool Call    |
+----------+----------+
           |
           v
+---------------------+
|   Redcase MCP       |
+----------+----------+
           |
           v
+---------------------+
| Redmine + Redcase   |
+---------------------+
```

---
<img width="1536" height="1024" alt="Redcase Ai TestCase Gen High Level Process DWH6" src="https://github.com/user-attachments/assets/05d70c78-453f-41bd-be79-4413af156d8c" />

