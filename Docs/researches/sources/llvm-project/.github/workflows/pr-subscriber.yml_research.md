# Research: sources/llvm-project/.github/workflows/pr-subscriber.yml

## Purpose
Automatically updates PR watchers/subscribers when labels are applied to pull requests.

## Important APIs/data structures
Single `auto-subscribe` job calls `github-automation.py pr-subscriber` with PR and label data.

## Control flow
On `pull_request_target` labeled events, it checks out automation scripts from main, installs requirements, creates an app token, and updates watchers.

## Dependencies
Depends on GitHub App secrets, members/content/pull-request permissions, and LLVM git automation.

## Integration points
Connects PR labels to maintainer subscription workflows.

## Risks
Label mapping is external to the workflow; pull_request_target permissions require careful script trust boundaries.

## Test/build signals
Watcher updates and workflow success are the signals.
