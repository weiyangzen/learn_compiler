# Research: sources/llvm-project/.github/workflows/issue-subscriber.yml

## Purpose
Automatically updates issue watchers/subscribers when labels are applied to issues.

## Important APIs/data structures
Single `auto-subscribe` job runs `github-automation.py issue-subscriber` with issue number and label name.

## Control flow
On `issues.labeled`, it sparse-checks out automation scripts from main, installs requirements, creates a GitHub App token, and runs the subscriber command.

## Dependencies
Depends on app-token secrets with members/content/issues permissions and `llvm/utils/git` automation.

## Integration points
Routes labeled issues to interested maintainers or teams according to automation rules outside this workflow.

## Risks
Behavior depends on automation script configuration not present in this file; label renames can break subscription mapping.

## Test/build signals
Workflow success and watcher/comment side effects on labeled issues are the signals.
