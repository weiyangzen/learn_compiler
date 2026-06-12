# Research: sources/linux/tools/perf/tests/workloads/thloop.c

## Purpose
This workload creates one or more threads spinning in a named `test_loop()` symbol so perf report tests can inspect multi-threaded samples and symbol attribution.

## Important APIs/data structures
Important elements are volatile `sig_atomic_t done`, `noinline void test_loop(void)`, `thfunc()` as the pthread entry, and dynamically allocated `pthread_t *thread_list`. Runtime arguments configure seconds and thread count.

## Control flow
`thloop()` parses duration and thread count, validates both are positive, installs signal handlers, allocates the thread list, starts worker threads from index 1 through `nt - 1`, arms an alarm, and runs `test_loop()` on the main thread. On exit or creation failure it sets `done` as needed, joins started threads, frees the array, and returns an error code.

## Dependencies
It depends on pthread creation/join, POSIX signals and alarms, allocation through `calloc()`, Linux compiler attributes, and perf workload registration.

## Integration points
Perf tests can use the named `test_loop` symbol and multiple threads to validate thread-aware sampling and reporting. Passing `test_loop` through a function pointer also keeps the worker entry generic.

## Risks
Large thread counts can fail allocation or `pthread_create()`. If one worker fails to start, already-started workers are signaled to exit and joined. Signal delivery controls completion, so blocked alarms can leave threads spinning.

## Test/build signals
Build success confirms pthread support. Runtime success is return `0` after all threads join; invalid arguments or thread/allocation failures return `1`.
