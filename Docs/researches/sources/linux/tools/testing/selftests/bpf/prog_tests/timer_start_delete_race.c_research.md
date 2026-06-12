# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/timer_start_delete_race.c

## Purpose
This file stresses a race between `bpf_timer_start()` and map element deletion that could otherwise produce a use-after-free when a timer is started after its backing memory is scheduled for RCU freeing.

## Important APIs/data structures
The entry point is `test_timer_start_delete_race()`. `struct ctx` shares the skeleton pointer, start/stop flags, and error count between two pthreads. `start_timer_thread()` repeatedly runs the BPF `start_timer` program; `delete_elem_thread()` repeatedly runs `delete_elem`.

## Control flow
The test opens and loads the skeleton, creates two threads, pins them to CPU 0 and CPU 1, then flips `ctx.start`. Each thread loops up to `ITERATIONS` while checking `ctx.stop`, running its assigned BPF program through `bpf_prog_test_run_opts()` and incrementing `errors` on test-run failure or nonzero retval. After joining both threads, userspace asserts `errors == 0` and destroys the skeleton.

## Dependencies
It depends on pthreads, CPU affinity APIs, generated `timer_start_delete_race.skel.h`, BPF timer/map behavior, and usually benefits from KASAN or similar kernel diagnostics to catch the underlying UAF if present.

## Integration points
The selftest runner invokes `test_timer_start_delete_race()`. The BPF skeleton supplies the two active race operations; userspace supplies concurrency and CPU placement.

## Risks
The test is intentionally probabilistic. It may not reproduce a race on every run, and a real regression may appear as a kernel crash, KASAN report, hang, or thread error. CPU affinity calls are not asserted in the thread bodies, so constrained affinity environments can reduce race pressure.

## Test/build signals
Passing userspace signals are successful thread creation, clean joins, and zero per-thread errors. Stronger validation comes from the absence of KASAN reports or kernel crashes during the run.
