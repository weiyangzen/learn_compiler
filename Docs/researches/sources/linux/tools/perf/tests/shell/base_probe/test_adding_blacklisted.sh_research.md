# Research: sources/linux/tools/perf/tests/shell/base_probe/test_adding_blacklisted.sh

## Purpose
Ensures blacklisted kernel functions cannot be added as probes.

## Important APIs/Data Structures
The file's public surface is its shell/Python/Makefile entry points and helper functions. Important names are the local test functions, exported variables, command-line flags, and any sourced helper APIs mentioned by the script.

## Control Flow
Sources common setup, gathers blacklist functions, attempts kprobe insertion with and without DWARF paths, and confirms absent events. It exits nonzero on failed checks and commonly uses exit code 2 for unsupported environments.

## Dependencies
Tracefs kprobe_events, kernel blacklist, optional vmlinux debuginfo, and common probe helpers.

## Integration Points
This file is part of the perf shell test tree and is invoked either directly by `perf test` shell dispatch, by another shell test, or by the CoreSight build/install recursion depending on file type.

## Risks
Results are environment-sensitive: permissions, kernel configuration, available PMUs, installed symbols, toolchain support, and temporary filesystem behavior can change whether the test runs, skips, or fails.

## Test/Build Signals
The primary signal is the process exit status plus diagnostic stdout/stderr. For helper files, downstream tests provide the observable pass/fail signal.
