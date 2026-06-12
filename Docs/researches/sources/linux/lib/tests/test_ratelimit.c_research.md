# Research: sources/linux/lib/tests/test_ratelimit.c

## Purpose
This KUnit suite tests `___ratelimit()` behavior for deterministic burst/interval cases and concurrent stress with multiple kernel threads.

## Important APIs/Data Structures
The smoke test uses `DEFINE_RATELIMIT_STATE(testrl, TESTRL_INTERVAL, 3)`. The stress path uses `struct ratelimit_state stressrl`, `struct stress_kthread`, `kthread_run()`, `kthread_stop()`, `ratelimit_state_reset_miss()`, and `cpu_online_mask`.

## Control Flow
`test_ratelimit_smoke()` consumes the configured burst, waits fractional and full intervals with `schedule_timeout_idle()`, checks reset behavior, tests disabled burst, tests zero interval as unlimited, and re-enables interval limiting. `test_ratelimit_stress()` creates one low-priority worker per online CPU. Workers repeatedly call `___ratelimit()` until `doneflag` is set, count allowed and limited attempts, then record missed messages. The parent stops threads and asserts total outcomes match attempts and limited calls match missed counts.

## Dependencies
The file depends on KUnit, ratelimit internals, scheduler timeouts, kthreads, CPU masks, and module support.

## Integration Points
It registers suite `lib_ratelimit` with `KUNIT_CASE_SLOW()` cases. It exercises both single-state deterministic use and shared-state concurrent contention.

## Risks
The suite is timing-sensitive and intentionally slow. Shared globals (`testrl`, `stressrl`, `doneflag`) must be in a clean state for reliable repeated execution. Thread creation failure handling currently checks the allocation pointer in the creation assertion, so a bad task pointer could be underreported.

## Test/Build Signals
Passing tests indicate burst accounting, interval resets, disabled/unlimited modes, missed-count accounting, and concurrent ratelimit state updates behave consistently.
