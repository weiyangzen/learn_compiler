# Research: sources/llvm-project/.github/workflows/commit-access-review.py

## Purpose
Audits LLVM committers for recent contribution activity and writes a triage list for maintainers.

## Important APIs/data structures
Defines `User` with authored/merged/reviewed counters and functions `check_manual_requests`, `get_num_commits`, `get_review_count`, `count_prs`, and `main`.

## Control flow
The script queries manual commit-access requests, walks merged PRs and repository commit history since a threshold date, counts author/merger/reviewer activity, removes users meeting threshold, and writes remaining candidates for triage.

## Dependencies
Uses PyGithub, GitHub GraphQL search/history queries, `requests`, `datetime`, concurrency helpers, and a GitHub token from the workflow.

## Integration points
Driven by `commit-access-review.yml`; its output becomes an uploaded artifact and seed for a commit-access review issue.

## Risks
Uses PyGithub private requester APIs; GitHub search semantics and rate limits can affect counts; duplicate `re` import is harmless but indicates light maintenance drift.

## Test/build signals
Script execution, generated triage artifact, and issue creation in the scheduled workflow are the build signals.
