# Research: sources/llvm-project/.github/workflows/merged-prs.yml

## Purpose
Adds buildbot information to first merged PRs from new contributors.

## Important APIs/data structures
Single `buildbot_comment` job with pull request target trigger and issue/comment permissions.

## Control flow
It checks out automation scripts from main, installs requirements, and runs a GitHub automation command to comment when a qualifying first PR is merged.

## Dependencies
Depends on `llvm/utils/git/github-automation.py`, Python requirements, and PR metadata.

## Integration points
Helps onboard contributors to buildbot expectations after their first merged change.

## Risks
First-contributor detection and comment text live outside this workflow; pull_request_target requires conservative checkout behavior.

## Test/build signals
Workflow success and PR comment creation are the signals.
