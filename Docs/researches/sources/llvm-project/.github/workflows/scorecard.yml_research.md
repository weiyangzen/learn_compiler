# Research: sources/llvm-project/.github/workflows/scorecard.yml

## Purpose
Runs OpenSSF Scorecard supply-chain security analysis and uploads SARIF.

## Important APIs/data structures
Single `analysis` job with security-events write permission and optional artifact/SARIF upload.

## Control flow
On branch protection changes and schedule, it checks out code, runs scorecard-action, uploads the SARIF artifact, and sends SARIF to code scanning.

## Dependencies
Depends on ossf/scorecard-action, checkout, upload-artifact, and CodeQL SARIF upload action.

## Integration points
Provides repository-level supply-chain health reporting through GitHub code scanning.

## Risks
Scorecard findings may be noisy for a large monorepo; scheduled results depend on external action behavior.

## Test/build signals
Generated SARIF artifact and code-scanning upload are the signals.
