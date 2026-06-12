# Research: sources/llvm-project/.github/workflows/gha-codeql.yml

## Purpose
Runs CodeQL analysis for GitHub Actions workflow code under `.github`.

## Important APIs/data structures
Single `codeql` job initializes CodeQL with `languages: actions` and `queries: security-extended`.

## Control flow
On `.github` PRs or scheduled runs, it sparse-checks out `.github/`, initializes CodeQL, and performs analysis with security-event upload permission.

## Dependencies
Uses checkout and GitHub CodeQL action v4.35.2.

## Integration points
Adds supply-chain/security scanning specifically for GitHub Actions configuration.

## Risks
Concurrency is workflow-wide, so scheduled and PR runs can cancel each other; sparse checkout limits analysis to `.github` by design.

## Test/build signals
CodeQL analysis completion and uploaded security alerts/SARIF are the signals.
