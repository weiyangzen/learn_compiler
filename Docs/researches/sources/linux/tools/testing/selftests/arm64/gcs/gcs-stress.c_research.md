# Research: sources/linux/tools/testing/selftests/arm64/gcs/gcs-stress.c

## Purpose
Stress orchestrator for GCS context-switch tests. It starts multiple `gcs-stress-thread` processes, monitors their output, periodically signals active children, and reports one kselftest result per child.

## Important APIs/Data Structures
`struct child_data` tracks name, buffered stdout, PID, stdout fd, output/exit flags, exit status, and signal. Helpers mirror the FP stress harness: `start_thread()`, `child_output_read()`, `child_output()`, `child_tickle()`, `child_stop()`, `child_cleanup()`, and `drain_output()`.

## Control Flow
`main()` parses `--timeout`, counts CPUs, skips if GCS is not available, creates `cpus + 1` children, synchronizes startup via a pipe, then enters an epoll loop. It waits for all children to emit output, sends `SIGUSR1` tickles during quiet periods, decrements timeout, and on completion or signal terminates and cleans every child.

## Dependencies
Depends on `gcs-stress-thread` executable in the working directory, epoll, fork/exec, signal handling, auxv HWCAP_GCS, and kselftest.

## Integration Points
Provides the high-concurrency runtime validation for GCS save/restore and migration behavior.

## Risks
The helper name is passed as `gcs-stress-thread` without `./`, so execution depends on the kselftest run environment/path behavior. Process count scales with CPU count. A child with no startup output is considered a failure.

## Test/Build Signals
Reports skip if GCS is absent. Otherwise the plan equals the number of stress children, and each child passes only if it produced output and exited with status 0 after cleanup.
