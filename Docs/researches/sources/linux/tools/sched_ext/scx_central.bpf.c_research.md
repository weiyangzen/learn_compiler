# Research: sources/linux/tools/sched_ext/scx_central.bpf.c

## Purpose
This BPF scheduler demonstrates centralized scheduling decisions in sched_ext. A designated central CPU dispatches work for all CPUs from a global queue, while other CPUs request tasks by kicking the central CPU.

## Important APIs/Data Structures
Key state includes `central_cpu`, `nr_cpu_ids`, `slice_ns`, `central_q`, resizable arrays `cpu_gimme_task` and `cpu_started_at`, `central_timer`, and counters for queued, dispatch, timer, mismatch, retry, and overflow events. It defines `UEI_DEFINE(uei)` and `central_ops`.

## Control Flow
`central_select_cpu()` steers wakeups to the central CPU. `central_enqueue()` inserts per-CPU kthreads directly into local DSQs with preemption, otherwise pushes PIDs into `central_q` or a fallback DSQ on overflow. `central_dispatch()` on the central CPU services requesting CPUs then itself; on other CPUs it consumes fallback work or marks `cpu_gimme_task` and kicks central. A periodic timer checks slices and kicks CPUs for preemption. `central_init()` creates the fallback DSQ and initializes the timer.

## Dependencies
It depends on sched_ext DSQ kfuncs, BPF queue maps, BPF timers, task lookup by PID, resizable arrays, and common sched_ext compatibility helpers.

## Integration Points
Userspace `scx_central.c` sets rodata, resizes arrays, loads `central_ops`, and reads counters. Exit info is reported through UEI.

## Risks
Queueing by PID can lose tasks if a PID exits before dispatch. Centralized dispatch can run out of dispatch slots. Timer CPU pinning may be unavailable, and the fallback path must avoid starving kernel threads.

## Test/Build Signals
Successful load creates `FALLBACK_DSQ_ID`. Userspace prints total/local/queued/lost and timer/dispatch counters; mismatch, retry, and overflow counters indicate stress or correctness risks.
