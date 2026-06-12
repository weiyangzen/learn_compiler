# Research: sources/linux/tools/perf/tests/shell/coresight/thread_loop_check_tid_10.sh

## Purpose
Checks CoreSight AUX trace TID mapping for ten threads.

## Important APIs/Data Structures
The file's public surface is its shell/Python/Makefile entry points and helper functions. Important names are the local test functions, exported variables, command-line flags, and any sourced helper APIs mentioned by the script.

## Control Flow
Records thread_loop with SHOW_TID=1 and `-s`, captures stdout TIDs, then verifies perf AUX data against them. It exits nonzero on failed checks and commonly uses exit code 2 for unsupported environments.

## Dependencies
Coresight.sh, thread_loop binary, cs_etm, perf record, and perf_dump_aux_tid_verify.

## Integration Points
This file is part of the perf shell test tree and is invoked either directly by `perf test` shell dispatch, by another shell test, or by the CoreSight build/install recursion depending on file type.

## Risks
Results are environment-sensitive: permissions, kernel configuration, available PMUs, installed symbols, toolchain support, and temporary filesystem behavior can change whether the test runs, skips, or fails.

## Test/Build Signals
The primary signal is the process exit status plus diagnostic stdout/stderr. For helper files, downstream tests provide the observable pass/fail signal.
