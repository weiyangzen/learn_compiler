# Research: sources/llvm-project/.github/workflows/commit-access-greeter.yml

## Purpose
Greets newly opened commit-access issues by posting standard automation comments.

## Important APIs/data structures
Issue-triggered workflow with a `commit-access-greeter` job using `github-automation.py commit-access-greeter`.

## Control flow
When an issue is opened with matching context, the job checks out automation scripts, installs requirements, and runs the greeter command with issue metadata and token access.

## Dependencies
Depends on `llvm/utils/git/github-automation.py`, Python requirements, issue write permissions, and GitHub issue events.

## Integration points
Supports LLVM's commit access request process by standardizing first response behavior.

## Risks
Message correctness and permissions live in the external automation script; issue labels/templates must keep matching the command's expectations.

## Test/build signals
Workflow success and visible issue comments are the operational signals.
