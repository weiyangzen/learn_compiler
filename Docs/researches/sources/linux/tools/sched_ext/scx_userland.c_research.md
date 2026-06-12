# Research: sources/linux/tools/sched_ext/scx_userland.c

## Purpose

`scx_userland.c` is the userspace scheduling policy for the `scx_userland` sched_ext demo. It implements simple CFS-like vruntime ordering in userspace while the paired BPF program handles kernel callbacks and queue transfer.

## Important APIs/Data Structures

`struct enqueued_task` stores per-PID runtime and floating-point vruntime in a BSD `LIST`. `tasks` is a preallocated array sized from `/proc/sys/kernel/pid_max` to avoid allocation on scheduling paths. `enqueued_fd` and `dispatched_fd` are BPF queue map file descriptors. `batch_size` controls how many tasks are dispatched per scheduler iteration. Stats counters track userspace vruntime enqueue/dispatch/failure totals.

## Control Flow

`pre_bootstrap()` allocates task state, switches the scheduler process itself to `SCHED_EXT`, parses CLI options, and locks memory. `bootstrap()` opens/loads/attaches BPF, passes CPU count and scheduler PID through rodata, captures map FDs, and starts a stats thread. The main loop drains BPF enqueue records into a vruntime-sorted list, dispatches up to `batch_size` lowest-vruntime PIDs into the dispatch queue, and yields so the BPF side can run other tasks. Cleanup detaches, joins the stats thread, reports UEI state, and restarts if requested.

## Dependencies

The file depends on libbpf, sched_ext common userspace helpers, pthreads, `syscall(__NR_sched_setscheduler)`, `mlockall()`, BSD queue macros, and the generated `scx_userland.bpf.skel.h`. It shares enqueue record layout through `scx_userland.h`.

## Integration Points

It is tightly coupled to `scx_userland.bpf.c`: userspace drains `enqueued`, populates `dispatched`, writes BSS scheduling counters, and reads BPF enqueue counters for display. The process must run under sched_ext so the BPF side can explicitly schedule it when work arrives.

## Risks

Preallocating by `pid_max` can be memory-heavy; the help text warns about OOMs. The sorted list is O(n) per enqueue and suitable only as a demo. Floating-point vruntime is easy to reason about in userspace but is not a kernel-grade precision model. If dispatch queue updates fail, work is reinserted but progress can stall.

## Test/Build Signals

Build requires pthread and libbpf support plus a generated skeleton. Runtime success shows the stats table changing, no failed dispatches, and tasks moving through BPF and vruntime counters. `-b` exercises batching, while `-v` exposes libbpf diagnostics.
