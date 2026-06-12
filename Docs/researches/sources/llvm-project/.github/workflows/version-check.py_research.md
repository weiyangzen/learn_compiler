# Research: sources/llvm-project/.github/workflows/version-check.py

## Purpose
Checks that LLVM project version files match release tag expectations.

## Important APIs/data structures
Defines `get_version_from_tag(tag)` and command-line logic comparing tag-derived version data with source files.

## Control flow
The script parses a tag into version components and validates checked-out source version metadata against that expected version.

## Dependencies
Depends on Python regex/string parsing and source version files available in the checkout.

## Integration points
Called by `version-check.yml` on release-related pushes and PRs.

## Risks
Tag format assumptions are central; version file locations must remain stable.

## Test/build signals
Script exit status in the version-check workflow is the signal.
