# Research: sources/llvm-project/.github/workflows/release-binaries-all.yml

## Purpose
Coordinates release binary builds across supported runner targets by calling the reusable release-binaries workflow.

## Important APIs/data structures
Jobs include `setup-variables` and matrix `release-binaries-all`; inputs expose release version and upload controls.

## Control flow
It normalizes workflow inputs, expands a runner matrix, and invokes `release-binaries.yml` for each target with required secrets.

## Dependencies
Depends on reusable workflow calls, release manager secrets, and supported runner labels.

## Integration points
Provides one button/scheduled path to build all official LLVM release binary packages.

## Risks
Matrix target list must match supported release platforms; upload flag mistakes can publish unintended assets.

## Test/build signals
Successful child workflow runs per runner are the signals.
