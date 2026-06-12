# Research: sources/linux/scripts/livepatch/Makefile

## Purpose
This standalone Makefile provides developer checks for livepatch scripts.

## Important APIs/Data Structures
Variables are `SHELLCHECK`, discovered with `which shellcheck`, and `SRCS`, currently `klp-build`. Targets are `help` and `check`.

## Control Flow
The default target prints help. The `check` target errors if `shellcheck` is unavailable, otherwise runs shellcheck with optional `SHELLCHECK_OPTIONS` against `SRCS`.

## Dependencies
It depends on GNU make and optional `shellcheck`.

## Integration Points
It is explicitly not part of normal kbuild; developers can run it in the livepatch scripts directory.

## Risks
`SRCS` references tooling not included in this work item, so check behavior depends on sibling files. Missing shellcheck is a hard error for `make check`.

## Test/Build Signals
Pass signal is `make check` completing shellcheck without findings.
