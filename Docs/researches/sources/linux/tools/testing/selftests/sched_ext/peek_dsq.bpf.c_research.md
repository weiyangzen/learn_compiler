# Research: sources/linux/tools/testing/selftests/sched_ext/peek_dsq.bpf.c

## Purpose
Implements BPF-side testing of DSQ create, destroy, insert, move, and future/compat `scx_bpf_dsq_peek()` behavior under workload pressure.

## Important APIs/Data Structures
Important globals include DSQ ids, phase results, enqueue/dispatch counters, debug ksym flag, stress counters, and `peek_results` map. Helpers include `get_random_dsq_id()`, `record_peek_result()`, and `scan_dsq_pool()`. Callbacks are enqueue, dispatch, init, and exit.

## Control Flow
Init checks whether the peek kfunc exists, initializes counters/results, creates a test DSQ, real DSQ, and pool of stress DSQs, and clears the result map. The first enqueue peeks empty DSQ, inserts a task to the test DSQ, and records expected task. Dispatch peeks that DSQ, records pid, moves to local, then services real/stress DSQs. Exit destroys all created DSQs and records UEI.

## Dependencies
Depends on sched_ext DSQ kfuncs, compatibility wrapper `__COMPAT_scx_bpf_dsq_peek`, BPF maps, `bpf_ksym_exists`, and UEI.

## Integration Points
Paired with `peek_dsq.c`, which starts workload threads and validates BPF result fields and map samples.

## Risks
Peek functionality may be absent; the test records support and userspace may skip. Concurrent DSQ stress can make exact sample counts variable.

## Test/Build Signals
Pass requires created DSQs to work, UEI clean exit, and userspace-visible phase results matching expected task/pid when peek is supported.
