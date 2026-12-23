# DAY 5 ASSIGNMENT: TECHNICAL WRITING

## A) USER MANUAL PROCEDURE

### Task: Creating a GitHub Repository and Making Your First Commit

#### 1. Prerequisites
- A computer with internet access.
- A GitHub account.
- Git installed on the computer.
- Git configured with a username and email.
- A code editor such as Visual Studio Code.

#### 2. Procedure

**Step 1: Open GitHub**
- Action: Open https://github.com in a web browser.
- Expected result: The GitHub homepage appears.

**Step 2: Sign in**
- Action: Enter the GitHub username and password.
- Expected result: The GitHub dashboard appears.

**Step 3: Create a repository**
- Action: Click the New repository option.
- Expected result: The repository creation page appears.

**Step 4: Enter repository details**
- Action: Enter `my-first-project` as the repository name.
- Expected result: The repository name appears in the name field.

**Step 5: Initialize the repository**
- Action: Select the Add a README file option.
- Expected result: The README option is selected.

**Step 6: Create the repository**
- Action: Click Create repository.
- Expected result: GitHub displays the newly created repository.

**Step 7: Open the terminal**
- Action: Open PowerShell on Windows or Terminal on macOS/Linux.
- Expected result: A terminal window appears.

**Step 8: Clone the repository**
- Action: Run `git clone https://github.com/YOUR_USERNAME/my-first-project.git`.
- Expected result: Git downloads the repository to the computer.

**Step 9: Enter the project directory**
- Action: Run `cd my-first-project`.
- Expected result: The terminal is now inside the project directory.

**Step 10: Create a project file**
- Action: Run `New-Item index.py -ItemType File` in PowerShell (or `touch index.py` on macOS/Linux).
- Expected result: An empty Python file named `index.py` appears.

**Step 11: Stage the file**
- Action: Run `git add index.py`.
- Expected result: Git stages the new file for committing.

**Step 12: Create the first commit**
- Action: Run `git commit -m "Add first project file"`.
- Expected result: Git creates a commit containing the new file.

**Step 13: Push the changes**
- Action: Run `git push origin main`.
- Expected result: The new commit is uploaded to GitHub.

#### 3. Screenshot Description
Include a screenshot of the GitHub repository page showing the repository name `my-first-project`, the `index.py` file, the README.md file, and the latest commit message. This demonstrates that the repository was created and the first commit was uploaded.

#### 4. Troubleshooting
**Common error: `git` is not recognized as a command.**
Cause: Git may not be installed or its installation directory may not be included in the system PATH.
Solution:
1. Download and install Git from https://git-scm.com/.
2. Ensure Git is added to the system PATH during installation.
3. Restart the terminal.
4. Run `git --version` to confirm that Git is available.

---

## B) API REFERENCE ENTRY

### Create a New Project Task

**HTTP Method:** POST  
**Endpoint:** `/projects/{project_id}/tasks`

**Description:** Creates a new task inside an existing project. An authenticated user provides a task title, optional description, assignee, due date, and priority. The server validates the request and returns the created task.

### 1. Request Parameters

#### Path Parameters
| Parameter | Type | Required | Description |
|---|---|---|---|
| `project_id` | Integer | Yes | Unique identifier of the project where the task will be created. |

#### Query Parameters
None.

#### Request Body Parameters
| Parameter | Type | Required | Description |
|---|---|---|---|
| `title` | String | Yes | Name or title of the task. |
| `description` | String | No | Additional details about the task. |
| `assignee_id` | Integer | Yes | Unique ID of the user assigned to the task. |
| `due_date` | String (Date) | Yes | Task deadline in `YYYY-MM-DD` format. |
| `priority` | String | Yes | Task priority: `low`, `medium`, or `high`. |

### 2. Request Headers
| Header | Required | Description |
|---|---|---|
| `Authorization` | Yes | Bearer token used to authenticate the user. |
| `Content-Type` | Yes | Must be `application/json`. |
| `Accept` | No | Specifies that the client expects a JSON response. |

### 3. Example Request
**POST** `/projects/101/tasks`

```http
Authorization: Bearer YOUR_ACCESS_TOKEN
Content-Type: application/json
Accept: application/json
```

Request body:
```json
{
  "title": "Complete project documentation",
  "description": "Prepare and review the project technical documentation.",
  "assignee_id": 25,
  "due_date": "2027-01-15",
  "priority": "high"
}
```

### 4. Successful Response
**HTTP Status Code: 201 Created**  
Description: The task has been successfully created.

```json
{
  "id": 501,
  "project_id": 101,
  "title": "Complete project documentation",
  "description": "Prepare and review the project technical documentation.",
  "assignee_id": 25,
  "due_date": "2027-01-15",
  "priority": "high",
  "status": "pending",
  "created_at": "2026-12-23T10:30:00Z"
}
```

### 5. Possible HTTP Response Codes
| Status Code | Name | Description |
|---|---|---|
| 201 | Created | The task was successfully created. |
| 400 | Bad Request | The request contains invalid data or an incorrectly formatted date. |
| 401 | Unauthorized | Authentication is missing or the access token is invalid. |
| 403 | Forbidden | The authenticated user does not have permission to create tasks in the project. |
| 404 | Not Found | The specified project or assignee does not exist. |
| 409 | Conflict | The request conflicts with an existing resource or project constraint. |
| 422 | Unprocessable Entity | The request fields fail validation, such as an unsupported priority value. |
| 500 | Internal Server Error | An unexpected server-side error occurred. |

### 6. Additional Notes
- The user must be authenticated before creating a task.
- The project must exist.
- The assignee must be a valid user.
- The priority must be one of `low`, `medium`, or `high`.
- The due date must follow the `YYYY-MM-DD` format.
- A successful request returns the created task and its unique ID.

## CONCLUSION
This assignment demonstrates two important technical writing skills: creating clear, user-friendly procedures and writing structured API reference documentation. The user manual guides beginners through a practical GitHub workflow, while the API reference explains how developers can integrate with a task creation endpoint accurately and consistently.
