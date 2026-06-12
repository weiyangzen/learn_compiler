# Research: sources/linux/tools/testing/selftests/mqueue/mq_perf_tests.c

## Purpose
`mq_perf_tests.c` measures POSIX message queue send/receive performance for empty and nearly full queues, different priority patterns, and optional continuous high-depth workloads pinned to selected CPUs.

## Important APIs/Data Structures
- Uses popt options for `--continuous/-c`, `--fake/-f`, and `--path/-p`.
- Tracks CPU affinity with dynamically allocated `cpu_set_t`, `cpus_to_pin[]`, and worker thread ids.
- Tracks saved and current mqueue sysctl limits and `RLIMIT_MSGQUEUE`.
- `struct test test2[]` defines full-queue priority patterns: constant, increasing, decreasing, and random.
- Macros implement queue draining, untimed send, and timed send/receive measurement.

## Control Flow
- `main()` requires root, parses options, opens mqueue sysctls, saves limits, raises queue limits and priority, installs signal handlers, creates the queue unless fake mode is selected, and starts pinned worker threads.
- Normal mode starts one performance thread on the last online CPU. It measures empty-queue send/receive loops, then fills the queue and measures full-queue send/receive loops for each priority pattern.
- Continuous mode starts one thread per requested CPU that repeatedly fills and drains one message from a high-depth queue; fake mode instead busy-loops without mqueue traffic.
- `shutdown()` stops workers, closes/unlinks the queue, restores sysctls, frees CPU sets, and exits.

## Dependencies
- Requires root, POSIX mqueue support, writable `/proc/sys/fs/mqueue/msg_max` and `msgsize_max`, pthreads, popt, CPU affinity APIs, and `setpriority()`.
- Links with `-lrt -lpthread -lpopt`.

## Integration Points
- Built by the mqueue Makefile.
- Provides performance and stress data rather than strict functional TAP assertions.
- Continuous and fake modes are intended to be paired with external workloads to compare cache effects.

## Risks
- Busy-loop fake mode and continuous mode intentionally consume CPU until signaled.
- The program raises limits and nice priority; restoration relies on signal handling and shutdown paths.
- Timing uses per-thread CPU clocks, so affinity and scheduler behavior affect results.
- `MAX_CPUS` caps requested CPU handling at 64.

## Test/Build Signals
- Skips when not root.
- Prints initial/adjusted system state, queue attributes, clock resolution, total time, and nanoseconds per message.
- Fatal setup or mqueue errors exit through `shutdown()` with nonzero status.
