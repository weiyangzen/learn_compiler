# Research: sources/llvm-project/.github/workflows/commit-create-issue.py

## Purpose
Creates a GitHub issue from commit-access review output.

## Important APIs/data structures
Small Python entrypoint that reads generated triage content and uses GitHub API access to create an issue.

## Control flow
The workflow invokes this after `commit-access-review.py`; it formats the output into an issue body/title and posts it to the repository.

## Dependencies
Depends on PyGithub or GitHub API libraries installed by the workflow and on the token provided by `commit-access-review.yml`.

## Integration points
Bridges the review analysis artifact into an actionable GitHub issue for maintainers.

## Risks
If the review output is empty or malformed, issue content can be unhelpful; token scope controls whether issue creation succeeds.

## Test/build signals
The visible created issue and zero exit status in the review workflow are the signals.
