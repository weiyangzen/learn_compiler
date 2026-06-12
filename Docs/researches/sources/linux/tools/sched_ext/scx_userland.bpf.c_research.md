# Research: sources/linux/tools/sched_ext/scx_userland.bpf.c

## Purpose

`scx_userland.bpf.c` is the BPF half of a sched_ext demo where most scheduling policy runs in a userspace thread. The BPF program decides which tasks can stay in kernel DSQs, exports other runnable tasks to userspace through a queue map, and consumes userspace dispatch decisions from another queue map.

## Important APIs/Data Structures

`usersched_pid` and `num_possible_cpus` are rodata values set by the userspace loader. `enqueued` carries `struct scx_userland_enqueued_task` records to userspace. `dispatched` carries PIDs selected by userspace back to the kernel. `task_ctx_stor` stores per-task context. Counters `nr_failed_enqueues`, `nr_kernel_enqueues`, `nr_user_enqueues`, `nr_queued`, and `nr_scheduled` coordinate status with userspace.

## Control Flow

Initialization validates CPU count and scheduler PID. The enqueue path keeps the userspace scheduler task and restricted-affinity tasks in kernel scheduling, while globally runnable tasks are pushed to `enqueued` with PID, runtime, and weight. Dispatch first wakes the userspace scheduler when needed, then drains PIDs from `dispatched`, resolves them back to task references, and inserts them into the global DSQ. Idle updates kick CPUs when queued or scheduled work remains.

## Dependencies

The BPF code depends on `scx/common.bpf.h`, `scx_userland.h`, BPF queue maps, BPF task references, task local storage, and sched_ext helpers such as `scx_bpf_dsq_insert()`, `scx_bpf_kick_cpu()`, and default CPU selection.

## Integration Points

`scx_userland.c` sets rodata, drains `enqueued`, fills `dispatched`, and updates scheduling counters in BSS. The shared header defines the enqueue record format. The kernel sched_ext core invokes the BPF struct ops and receives final dispatches through DSQ insertion.

## Risks

The queue depth is finite, so bursts can increment failed enqueue counters. PID-based dispatch can race with task exit, which the code handles by skipping missing tasks. Correctness depends on the userspace scheduler task staying runnable under sched_ext and on careful synchronization of `nr_queued`/`nr_scheduled`. Tasks with restricted affinity are intentionally not handled by userspace policy.

## Test/Build Signals

Verifier/load success and nonzero `num_possible_cpus`/`usersched_pid` are required. Runtime signals are BPF enqueue counters printed by `scx_userland.c`, successful movement through `enqueued` and `dispatched`, and UEI exit records. Queue overflow or dispatch failures appear in failed counters.
