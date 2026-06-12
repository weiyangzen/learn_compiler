# Research: sources/llvm-project/.github/workflows/issue-write.yml

## Purpose
Centralized privileged workflow that posts or updates PR comments from artifacts produced by less-privileged checks.

## Important APIs/data structures
Triggers on completed workflow runs for formatting, email, release-note, lint, CI, issue-write test, and ids checks. Consumes a `workflow-args` artifact containing `comments*` and optional `pr_number*` files.

## Control flow
It downloads the artifact with the custom unprivileged-download action, reads comment JSON files via `github-script`, resolves the target PR when needed through a GraphQL associated-pull-request query, verifies updated comment IDs belong to `github-actions[bot]`, then creates or updates comments.

## Dependencies
Depends on checkout of the custom download action, GitHub REST/GraphQL APIs, `GITHUB_TOKEN` pull-request write permission, and artifact conventions used by producer workflows.

## Integration points
Decouples untrusted PR workflows from write-token comment posting while preserving feedback for contributors.

## Risks
The script contains an assignment-like condition `pr.baseRepository.owner.login = context.repo.owner` that should be reviewed; branch deletion and artifact JSON validity are handled but remain operational risks.

## Test/build signals
Presence of downloaded artifact IDs, successful comment creation/update, and final `cat comments*` dump are the signals.
