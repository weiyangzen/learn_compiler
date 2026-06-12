# Research: sources/llvm-project/.github/workflows/set-release-binary-outputs.sh

## Purpose
Parses a release tag or commit and writes release binary workflow outputs.

## Important APIs/data structures
Shell interface is `set-release-binary-outputs.sh <tag> <upload>` and writes `release-version`, `upload`, and `ref` to `$GITHUB_OUTPUT`.

## Control flow
It creates a temp output file if needed, treats all-hex tags as plain commits with release version 18 and upload false, otherwise validates `llvmorg-X.Y.Z(-rcN)` tags and strips the prefix.

## Dependencies
Depends on POSIX shell tools `grep`, `sed`, `mktemp`, and GitHub Actions `$GITHUB_OUTPUT` convention.

## Integration points
Supports older release binary workflows or helper steps that need normalized tag outputs.

## Risks
Hard-coded release version 18 for commits is stale-prone; `set -e` plus grep validation makes malformed tags fail fast.

## Test/build signals
Expected output variables and nonzero exit for invalid tags are the signals.
