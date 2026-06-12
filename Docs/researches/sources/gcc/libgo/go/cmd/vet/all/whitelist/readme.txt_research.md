# Research: sources/gcc/libgo/go/cmd/vet/all/whitelist/readme.txt

## Purpose
README for the vet whitelist directory that defines the matching contract for all sibling whitelist files.

## Important APIs/Data Structures
The important data structure is a line-oriented allowlist format: each diagnostic line matches vet output with line numbers removed, and duplicate counts still matter.

## Control Flow
There is no runtime control flow; the file acts as protocol documentation consumed by the whitelist comparison logic.

## Dependencies
It depends on sibling platform-specific whitelist files and on vet output formatting remaining comparable after line numbers are stripped.

## Integration Points
This document integrates with the `cmd/vet/all` test harness by defining what qualifies as a stable baseline entry and how platform splits are organized.

## Risks
If the README and the comparison logic diverge, maintainers may update whitelist files incorrectly or miss duplicate-count semantics.

## Test/Build Signals
The explicit notes about unordered line matching, duplicate significance, and platform-specific files are the main validation signals.
