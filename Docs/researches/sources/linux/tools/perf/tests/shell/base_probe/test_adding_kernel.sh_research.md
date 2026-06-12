# Research: sources/linux/tools/perf/tests/shell/base_probe/test_adding_kernel.sh

## Purpose
Exercises adding, listing, using, force-adding, and deleting kernel probes.

## Important APIs/Data Structures
The file's public surface is its shell/Python/Makefile entry points and helper functions. Important names are the local test functions, exported variables, command-line flags, and any sourced helper APIs mentioned by the script.

## Control Flow
Clears probes, adds vfs_getname probes through several options, validates perf list/probe output, records events, and removes wildcard probes. It exits nonzero on failed checks and commonly uses exit code 2 for unsupported environments.

## Dependencies
Tracefs kprobes, debuginfo when variable/return tests run, perf probe/list/record/script, and probe_vfs_getname helper.

## Integration Points
This file is part of the perf shell test tree and is invoked either directly by `perf test` shell dispatch, by another shell test, or by the CoreSight build/install recursion depending on file type.

## Risks
Results are environment-sensitive: permissions, kernel configuration, available PMUs, installed symbols, toolchain support, and temporary filesystem behavior can change whether the test runs, skips, or fails.

## Test/Build Signals
The primary signal is the process exit status plus diagnostic stdout/stderr. For helper files, downstream tests provide the observable pass/fail signal.
