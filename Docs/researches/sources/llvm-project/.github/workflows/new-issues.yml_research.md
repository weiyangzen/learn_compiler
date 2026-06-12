# Research: sources/llvm-project/.github/workflows/new-issues.yml

## Purpose
Labels newly opened issues using LLVM automation.

## Important APIs/data structures
Single `automate-issues-labels` job guarded by `main-branch-only` environment and app-token permissions.

## Control flow
On issue open, it creates a GitHub App token and runs the automation that computes/applies labels.

## Dependencies
Depends on GitHub App secrets, issue write permissions, and label automation configuration.

## Integration points
Feeds issue triage by applying consistent labels early in an issue lifecycle.

## Risks
Labeler rules can drift from project taxonomy; token permission failures stop labeling silently except for job failure.

## Test/build signals
Applied labels and workflow success are the signals.
