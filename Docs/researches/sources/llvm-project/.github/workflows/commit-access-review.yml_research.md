# Research: sources/llvm-project/.github/workflows/commit-access-review.yml

## Purpose
Schedules and manually runs the commit access review script and creates a tracking issue from its output.

## Important APIs/data structures
Workflow dispatch and scheduled triggers; permissions include `contents: read` and `issues: write`.

## Control flow
The job checks out sources, installs Python dependencies, creates a GitHub App token, runs `commit-access-review.py`, uploads the triage list, and invokes `commit-create-issue.py` to file the review issue.

## Dependencies
Depends on PyGithub requirements, app-token secrets, artifact upload, and the two local Python scripts.

## Integration points
Connects automated activity analysis to LLVM governance processes around commit access.

## Risks
Issue creation depends on secrets and token permissions; incorrect script output can create noisy or incomplete governance tasks.

## Test/build signals
Successful run script, `triagers` artifact upload, and issue creation are the workflow signals.
