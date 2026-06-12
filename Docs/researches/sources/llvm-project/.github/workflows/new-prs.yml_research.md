# Research: sources/llvm-project/.github/workflows/new-prs.yml

## Purpose
Greets and labels newly opened or synchronized pull requests.

## Important APIs/data structures
Jobs are `greeter` and `automate-prs-labels`; the latter uses app-token permissions and `new-prs-labeler.yml`.

## Control flow
The greeter checks out automation scripts and posts welcome guidance, while the label job creates an app token and runs label automation against changed files.

## Dependencies
Depends on pull_request_target, GitHub App secrets, `llvm/utils/git` automation, and `.github/new-prs-labeler.yml`.

## Integration points
Central PR triage entry point for contributor onboarding and subsystem labels.

## Risks
pull_request_target requires avoiding untrusted code execution; label map size and branch state can affect correctness.

## Test/build signals
PR comments/labels and workflow success are the signals.
