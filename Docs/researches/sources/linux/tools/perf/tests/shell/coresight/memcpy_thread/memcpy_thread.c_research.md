# Research: sources/linux/tools/perf/tests/shell/coresight/memcpy_thread/memcpy_thread.c

## Purpose
Creates configurable multithreaded memcpy traffic for CoreSight traces.

## Important APIs/Data Structures
The file's public surface is its shell/Python/Makefile entry points and helper functions. Important names are the local test functions, exported variables, command-line flags, and any sourced helper APIs mentioned by the script.

## Control Flow
Parses copy size, thread count, and loop count, spawns up to 256 threads, allocates source/destination buffers, and repeatedly copies. It exits nonzero on failed checks and commonly uses exit code 2 for unsupported environments.

## Dependencies
Pthread, malloc/memcpy, command-line bounds, and libc.

## Integration Points
This file is part of the perf shell test tree and is invoked either directly by `perf test` shell dispatch, by another shell test, or by the CoreSight build/install recursion depending on file type.

## Risks
Results are environment-sensitive: permissions, kernel configuration, available PMUs, installed symbols, toolchain support, and temporary filesystem behavior can change whether the test runs, skips, or fails.

## Test/Build Signals
The primary signal is the process exit status plus diagnostic stdout/stderr. For helper files, downstream tests provide the observable pass/fail signal.
