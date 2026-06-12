# Research: sources/linux/tools/testing/selftests/rseq/basic_test.c

## Purpose
This test validates the most basic rseq registration and CPU/node query path. It ensures that rseq's current CPU fields agree with scheduler-reported CPU placement across the calling process's allowed CPU set.

## Important APIs/Data Structures
The main helper is `test_cpu_pointer()`. It uses `sched_getaffinity()`, `sched_setaffinity()`, and `sched_getcpu()` alongside `rseq_current_cpu()`, `rseq_current_cpu_raw()`, `rseq_cpu_start()`, `rseq_fallback_current_node()`, and `rseq_current_node_id()`.

## Control Flow
`main()` registers the thread with `rseq_register_current_thread()`, runs `test_cpu_pointer()`, unregisters, and exits. `test_cpu_pointer()` iterates through every CPU in the original affinity mask, pins the process to that CPU, asserts scheduler and rseq CPU values match, checks NUMA node reporting, and restores the original affinity.

## Dependencies
The file depends on scheduler affinity APIs, assertions, and `rseq.h`. It relies on the rseq library correctly handling libc-owned or self-owned registrations.

## Integration Points
It is built as `basic_test` by the rseq Makefile and links against the local `librseq.so`. It provides a low-cost smoke test before the heavier concurrent tests.

## Risks
The test assumes it can set affinity to every CPU in its original mask. Container CPU policy, hotplug, or concurrent affinity management can cause false failures. It uses `assert()`, so compiling with `NDEBUG` would remove core checks, though the Makefile does not do that.

## Test/Build Signals
Success prints `testing current cpu` and exits zero. Registration failures or mismatched CPU/node values produce stderr diagnostics or assertion failures.
