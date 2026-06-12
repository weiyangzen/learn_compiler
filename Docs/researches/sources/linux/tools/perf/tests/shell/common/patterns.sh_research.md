# Research: sources/linux/tools/perf/tests/shell/common/patterns.sh

## Purpose
Exports reusable regex fragments for shell test output validation.

## Important APIs/Data Structures
The file's public surface is its shell/Python/Makefile entry points and helper functions. Important names are the local test functions, exported variables, command-line flags, and any sourced helper APIs mentioned by the script.

## Control Flow
Defines number, date/time, address, path, DSO, perf record, and perf trace line patterns with examples in comments. It exits nonzero on failed checks and commonly uses exit code 2 for unsupported environments.

## Dependencies
Shell environment exports consumed by base_* tests and Perl checkers.

## Integration Points
This file is part of the perf shell test tree and is invoked either directly by `perf test` shell dispatch, by another shell test, or by the CoreSight build/install recursion depending on file type.

## Risks
Results are environment-sensitive: permissions, kernel configuration, available PMUs, installed symbols, toolchain support, and temporary filesystem behavior can change whether the test runs, skips, or fails.

## Test/Build Signals
The primary signal is the process exit status plus diagnostic stdout/stderr. For helper files, downstream tests provide the observable pass/fail signal.
