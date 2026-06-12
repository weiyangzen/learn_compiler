# Research: sources/linux/tools/sched_ext/scx_sdt.bpf.c

## Purpose

`scx_sdt.bpf.c` is a sched_ext BPF scheduler example derived from `scx_simple` that demonstrates arena-backed scheduler-owned data structures. It schedules runnable tasks through a shared dispatch queue while allocating per-task data from a custom radix-tree-like arena allocator.

## Important APIs/Data Structures

`SCX_OPS_DEFINE(sdt_ops, ...)` registers sched_ext callbacks for CPU selection, enqueue, dispatch, task init/exit, scheduler init, and exit recording. `struct scx_allocator`, `struct sdt_pool`, `struct sdt_desc`, `struct sdt_chunk`, `struct sdt_data`, and `union sdt_id` implement the arena allocation tree shared with `scx_sdt.h`. `alloc_stats` and `DEFINE_SDT_STAT()` counters expose allocator and scheduler activity. `task_data_map` maps task storage keys to allocator IDs so `scx_task_data()`, `scx_task_alloc()`, and `scx_task_free()` can recover arena data.

## Control Flow

`scx_alloc_init()` sizes pools for descriptors, chunks, and data. Scheduler init creates `SHARED_DSQ` and initializes task data. Per-task initialization calls `scx_task_alloc()`, which finds a free arena index, writes a generation-stamped task ID, and stores that ID in BPF task storage. Enqueue paths count activity, prefer local insertion when the default selector finds an idle CPU, otherwise insert into `SHARED_DSQ`. Dispatch moves from the shared DSQ to the local CPU. Task exit frees the arena slot and updates descriptor availability upward.

## Dependencies

The file depends on `scx/common.bpf.h`, sched_ext BPF helpers, arena map support, task local storage, BPF struct ops, and shared declarations in `scx_sdt.h`. The allocator relies on verifier-friendly bounded loops and bitmap arithmetic.

## Integration Points

`scx_sdt.c` opens and attaches `sdt_ops`, then reads BSS counters from this program. `scx_sdt.h` is the ABI-like bridge for allocator structures and stats. Kernel integration happens through sched_ext callbacks and DSQ helper calls such as `scx_bpf_create_dsq()`, `scx_bpf_dsq_insert()`, and `scx_bpf_dsq_move_to_local()`.

## Risks

The allocator is complex for BPF code: bitmap updates, generation IDs, and descriptor availability must stay consistent across alloc/free paths. Bounded traversal limits can produce allocation failure if tree assumptions change. Any mismatch between task storage and arena slot lifetime can expose stale per-task data. The scheduler remains intentionally simple and does not implement advanced locality or preemption policy.

## Test/Build Signals

Successful BPF skeleton generation, verifier acceptance, and `SCX_OPS_LOAD()` are the main load signals. Runtime signals are the printed `stat_*` and `alloc_stats` counters from `scx_sdt.c`, plus UEI exit reports. Alloc/free balance can be checked by watching `active_allocs`, `free_ops`, and `arena_pages_used` while tasks churn.
