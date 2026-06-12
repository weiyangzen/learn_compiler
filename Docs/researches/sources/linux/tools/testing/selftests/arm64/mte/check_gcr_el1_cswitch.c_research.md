# Research: sources/linux/tools/testing/selftests/arm64/mte/check_gcr_el1_cswitch.c

## Purpose
Stress test for correct GCR_EL1/tag control state across context switches, forks, and threads.

## Important APIs/Data Structures
Constants `NUM_ITERATIONS`, `MAX_THREADS`, and `THREAD_ITERATIONS` bound workload size. `execute_thread()` repeatedly sets random `PR_SET_TAGGED_ADDR_CTRL` values and verifies `PR_GET_TAGGED_ADDR_CTRL`. `execute_test()` runs multiple pthreads. `mte_gcr_fork_test()` launches many child processes and aggregates exit status.

## Control Flow
`main()` runs MTE setup, sets a one-test plan, and evaluates `mte_gcr_fork_test()`. That function forks `NUM_ITERATIONS` children; each child creates `MAX_THREADS` threads. Every thread repeatedly chooses a tag mask and sync/async TCF mode, sets tagged-address control, reads it back, and fails on mismatch. Parent waits for all children and fails if any child reports failure.

## Dependencies
Depends on pthreads, `prctl(PR_SET_TAGGED_ADDR_CTRL/PR_GET_TAGGED_ADDR_CTRL)`, MTE common setup, and kselftest.

## Integration Points
Targets CPU context-switch correctness rather than memory access behavior, complementing the allocation/fault MTE tests.

## Risks
The workload is heavy: 1024 forks times 5 threads times 1000 prctl loops. `pthread_join()` stores a pointer return into an `int` array via cast, which is narrow but only compares `KSFT_FAIL`/`KSFT_PASS` values. Random seeding uses time and PID/TID, so exact masks vary per run.

## Test/Build Signals
Single kselftest result: "Verify that GCR_EL1 is set correctly on context switch". Requires pthread linkage from the Makefile.
