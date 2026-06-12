# Research: sources/llvm-project/.github/workflows/test-unprivileged-download-artifact.yml

## Purpose
Self-tests the custom unprivileged artifact download composite action.

## Important APIs/data structures
Jobs are `upload-test-artifact` and `test-download`; artifact names `artifact-name-1` and `artifact-name-2` are test fixtures.

## Control flow
First job creates and uploads test files. Second job checks out the custom action, downloads an artifact from the previous job using the action, and asserts contents match.

## Dependencies
Depends on upload-artifact, the custom `unprivileged-download-artifact` action, and artifact ID/run ID propagation.

## Integration points
Validates the action used by privileged comment workflows to read artifacts from untrusted runs.

## Risks
Test coverage is narrow but important for artifact-name matching and output behavior.

## Test/build signals
Content equality assertion and action outputs are the signals.
