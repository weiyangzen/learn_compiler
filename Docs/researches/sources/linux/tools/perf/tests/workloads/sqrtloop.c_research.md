# Research: sources/linux/tools/perf/tests/workloads/sqrtloop.c

## Purpose
This workload creates floating-point/libm activity in a child process by repeatedly calling `sqrt(rand())` for a fixed duration.

## Important APIs/data structures
State is limited to volatile `sig_atomic_t done`. `__sqrtloop()` runs the timed loop, while `sqrtloop()` forks a child and waits for it.

## Control flow
`sqrtloop()` parses an optional duration and calls `fork()`. The child runs `__sqrtloop(sec)`, which installs the alarm handler, arms `alarm(sec)`, and loops calling `sqrt(rand())` until signaled. The parent waits for the child and then returns.

## Dependencies
The file depends on libm `sqrt()`, C library `rand()`, POSIX `fork()`, `wait()`, signals, alarms, and perf workload registration. Build linkage must include math support where required.

## Integration points
Perf tests can use this workload to sample math-heavy userspace execution and parent/child process behavior.

## Risks
Fork failure returns `-1`. The result of `sqrt(rand())` is discarded, so compiler/linker settings must still preserve enough work for sampling. The child depends on `SIGALRM` for termination.

## Test/build signals
Build success confirms math and process APIs are available. Runtime success is the parent observing child completion after the configured duration.
