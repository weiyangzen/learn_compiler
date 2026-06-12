# Research: sources/linux/tools/perf/tests/shell/common/check_errors_whitelisted.pl

## Purpose
Checks stderr against a whitelist file.

## Important APIs/Data Structures
The file's public surface is its shell/Python/Makefile entry points and helper functions. Important names are the local test functions, exported variables, command-line flags, and any sourced helper APIs mentioned by the script.

## Control Flow
Loads regexps from the first argument, scans stdin, emits limited diagnostics for non-whitelisted lines, and returns failure on any unexpected line. It exits nonzero on failed checks and commonly uses exit code 2 for unsupported environments.

## Dependencies
Perl, whitelist files, and TESTLOG environment settings.

## Integration Points
This file is part of the perf shell test tree and is invoked either directly by `perf test` shell dispatch, by another shell test, or by the CoreSight build/install recursion depending on file type.

## Risks
Results are environment-sensitive: permissions, kernel configuration, available PMUs, installed symbols, toolchain support, and temporary filesystem behavior can change whether the test runs, skips, or fails.

## Test/Build Signals
The primary signal is the process exit status plus diagnostic stdout/stderr. For helper files, downstream tests provide the observable pass/fail signal.
