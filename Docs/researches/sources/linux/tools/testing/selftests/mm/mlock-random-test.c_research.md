# Research: sources/linux/tools/testing/selftests/mm/mlock-random-test.c

## Purpose
This test randomly exercises `mlock()` and `mlock2(MLOCK_ONFAULT)` over ranges inside allocated chunks. It verifies success within `RLIMIT_MEMLOCK` and failure without side effects when requested locks exceed the limit.

## Important APIs/data structures
The file uses `setrlimit(RLIMIT_MEMLOCK)`, libcap `cap_set_proc()` to drop capabilities including `CAP_IPC_LOCK`, `mlock()`, the local `mlock2_()` wrapper from `mlock2.h`, `munlock()`, `/proc/self/status` `VmLck`, and `/proc/self/smaps` `MMUPageSize`. Constants define a 256 KiB memlock limit, one within-limit chunk, one out-of-limit chunk, and 100 random iterations.

## Control flow
`main()` drops privileges/limits, allocates a within-limit chunk, runs randomized successful locks, unlocks/frees it, then allocates an out-of-limit chunk and runs randomized lock attempts that must fail. The successful test checks final `VmLck` does not exceed the aligned allocation by more than one page; the failure test checks `VmLck` is unchanged.

## Dependencies
It depends on `mlock2.h`, kselftest reporting, libcap, procfs status/smaps parsing, and kernel support for `mlock2`. It uses `malloc()` memory rather than mmap-backed explicit regions.

## Integration points
This file shares the `mlock2_()` syscall wrapper and `seek_to_smaps_entry()` helper with other mlock2 tests. It is a standalone mm selftest focused on randomized range selection and accounting invariants.

## Risks
Random seeds come from `time(NULL)`, so failures can be hard to reproduce without capturing timing. Procfs parsing assumes current `VmLck` and `MMUPageSize` formatting. Capability or rlimit changes can fail in restricted environments.

## Test/build signals
The plan contains two tests. Passing signals are `test_mlock_within_limit` and `test_mlock_outof_limit`; early failures use `ksft_exit_fail_msg()`.
