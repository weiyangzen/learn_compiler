# Research: sources/linux/arch/powerpc/platforms/cell/spufs/sched.c

## Purpose
- Implements the SPU scheduler for multiplexing many `spufs` contexts across a limited set of physical SPUs.
- Handles runqueue management, timeslicing, preemption, NUMA placement, gang affinity placement, and SPU load accounting.

## Important APIs/Data Structures
- `struct spu_prio_array`: priority-indexed runqueues plus a bitmap and waiter count.
- Global scheduler state: `spu_prio`, `spusched_task`, `spusched_timer`, `spuloadavg_timer`, and `spu_avenrun`.
- Core lifecycle APIs: `spu_activate()`, `spu_deactivate()`, `spu_yield()`, `spu_update_sched_info()`, `spu_set_timeslice()`, `spuctx_switch_state()`, `spu_sched_init()`, `spu_sched_exit()`.
- Internal bind/unbind helpers: `spu_bind_context()`, `spu_unbind_context()`, `spu_schedule()`, `spu_unschedule()`, `find_victim()`, and affinity helpers.

## Control Flow
- `spu_sched_init()` allocates the runqueue structure, starts timers, launches the `spusched` kernel thread, and creates `/proc/spu_loadavg`.
- `spu_activate()` tries to find an idle SPU, optionally preempts a lower-priority victim for RT contexts, otherwise enqueues the context or waits synchronously for `NOSCHED` contexts.
- `spu_bind_context()` associates the context with a physical SPU, installs IRQ callbacks, switches `ctx->ops` to `spu_hw_ops`, restores CSA state into hardware, and marks the context runnable.
- `spu_unbind_context()` saves hardware back to the CSA, clears callbacks, switches `ctx->ops` back to `spu_backing_ops`, drops MM association, and updates counters.
- Timer wakeups drive `spusched_thread()`, which iterates all active SPUs and calls `spusched_tick()` to enforce timeslices and schedule waiting contexts.
- Gang affinity logic computes a reference SPU and per-context offsets so related contexts prefer coordinated placement on the same node.

## Dependencies
- Consumes `cbe_spu_info` and hardware inventory exported by `spu_base.c`.
- Depends on save/restore primitives declared in `spufs.h` and generated from `switch.o`.
- Uses `sputrace.h` to emit trace events for context/scheduler transitions.

## Integration Points
- `context.c` seeds the scheduling fields that this file mutates.
- `run.c` and `file.c` rely on this scheduler to make contexts runnable and to maintain utilization statistics.
- `inode.c` writes affinity metadata on gangs/contexts that this file interprets at placement time.
- `spu_syscalls.c` can call back into `notify_spus_active()` through the registered callback table, ultimately reaching `do_notify_spus_active()`.

## Risks
- Lock ordering is intricate across `state_mutex`, per-node `list_mutex`, `runq_lock`, and gang affinity locks; the code explicitly documents retry loops and nested priority assumptions.
- Affinity placement is heuristic and can temporarily overcommit nodes or leave contexts unscheduled if assumptions about available SPUs fail.
- The scheduler mixes synchronous `NOSCHED` behavior and timesliced shared behavior in one codepath, increasing corner cases.

## Test/Build Signals
- Built into `spufs.o`.
- Creates `/proc/spu_loadavg`, which is the clearest runtime signal that scheduler init succeeded.
- `stat` files and tracepoints expose context-switch counts and timing accumulated by `spuctx_switch_state()`.
