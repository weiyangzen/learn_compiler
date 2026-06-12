# Research: sources/llvm-project/.github/workflows/unprivileged-download-artifact/action.yml

## Purpose
Composite action that downloads a named artifact from a workflow run without relying on privileged workflow-run checkout state.

## Important APIs/data structures
Inputs are `run-id` and `artifact-name`; outputs include `filename` and `artifact-ids`.

## Control flow
The action queries/list artifacts for the specified run, downloads matching artifact archives, extracts them, and reports discovered filenames/IDs.

## Dependencies
Depends on GitHub API access, shell tooling, and artifact naming conventions used by producer workflows.

## Integration points
Used by `issue-write.yml` to safely transfer comment payloads from completed untrusted workflows.

## Risks
Artifact API pagination/name matching and zip extraction assumptions are critical; empty outputs must be handled by callers.

## Test/build signals
The dedicated test workflow and non-empty outputs in consumers are the signals.
