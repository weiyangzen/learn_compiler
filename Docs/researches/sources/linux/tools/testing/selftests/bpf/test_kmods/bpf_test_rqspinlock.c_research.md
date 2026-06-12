# Research: sources/linux/tools/testing/selftests/bpf/test_kmods/bpf_test_rqspinlock.c

## Purpose
This kernel module stress-tests raw resilient queued spinlocks across normal thread context and NMI context. It creates CPU-bound workers plus perf-event NMIs, then records lock acquisition latency, success, and failure histograms.

## Important APIs/Data Structures
The module uses three `rqspinlock_t` locks, module parameters `test_mode`, `normal_delay`, and `nmi_delay`, per-CPU `struct rqsl_cpu_hist`, and arrays of `struct perf_event *` and `struct task_struct *`. `enum rqsl_mode` selects AA, ABBA, or ABBCCA lock pairing. `rqsl_get_lock_pair()` maps CPU and mode to worker/NMI locks.

## Control Flow
`bpf_test_rqspinlock_init()` validates mode and CPU count, initializes locks, creates one perf counter per nonzero CPU, allocates one worker per online CPU, binds each worker, and starts them. CPU 0 acts as coordinator: once other workers are ready, it enables perf events, waits five seconds, and pauses the test. Other workers repeatedly acquire their assigned lock with `raw_res_spin_lock_irqsave()`, delay, unlock if acquired, and record latency. `nmi_cb()` does the same from perf NMI context. Exit pauses, stops threads, releases perf events, and prints histograms.

## Dependencies
It depends on scheduler, SMP, delay, perf event, kthread, atomic, slab, and architecture `rqspinlock` support. The test needs enough online CPUs for the selected mode and functioning hardware CPU-cycle perf events.

## Integration Points
The module is built by `test_kmods/Makefile` and run as a loadable kernel stress test. Its output is kernel log data, not a user-space assertion stream.

## Risks
The test intentionally creates contention and NMI activity, so it can perturb a test machine. Timing-based signals depend on CPU count, perf availability, preemption behavior, and hardware. Incorrect cleanup would leave kthreads or perf events active, so the exit path is important.

## Test/Build Signals
Build requires architecture support for `raw_res_spin_lock_irqsave()`. Runtime success is successful module insertion, a five-second run, clean unload, and histogram output showing acquisition counts and failures.
