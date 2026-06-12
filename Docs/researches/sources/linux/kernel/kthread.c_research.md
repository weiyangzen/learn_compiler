# Research: sources/linux/kernel/kthread.c

## Purpose
`kthread.c` implements generic kernel thread creation, parking, stopping, CPU affinity handling, kthread workers, delayed kthread work, address-space borrowing, and optional block-cgroup association.

## Important APIs and Data Structures
- Core thread APIs: `kthread_create_on_node()`, `kthread_create_on_cpu()`, `kthread_bind()`, `kthread_bind_mask()`, `kthread_stop()`, `kthread_stop_put()`, `kthread_park()`, `kthread_unpark()`, and `kthread_should_stop()/park()`.
- Worker APIs: `kthread_create_worker_on_node()`, `kthread_create_worker_on_cpu()`, `kthread_worker_fn()`, `kthread_queue_work()`, `kthread_queue_delayed_work()`, `kthread_mod_delayed_work()`, flush/cancel/destroy helpers.
- Address-space APIs: `kthread_use_mm()` and `kthread_unuse_mm()`.
- Internal structures: `struct kthread`, `struct kthread_create_info`, `struct kthread_worker`, `struct kthread_work`, and `struct kthread_delayed_work`.

## Control Flow
Callers enqueue `struct kthread_create_info` on `kthread_create_list` and wake `kthreadd_task`. `kthreadd()` consumes creation requests and forks `kthread()`, which initializes state, reports completion to the creator, sleeps until first wake, applies default affinity, parks if requested, runs `threadfn(data)`, and exits through `kthread_exit()`.

Stop/park flows set bits in `struct kthread::flags`, wake the task, and wait on completions or inactive task states. Affinity flows bind threads before first wake or maintain preferred affinity across CPU hotplug and housekeeping changes.

Worker flow runs `kthread_worker_fn()`, which loops until stopped, pulls work from `worker->work_list`, executes callbacks, freezes if needed, and sleeps when idle. Delayed work uses an IRQ-safe timer callback to move work from delayed to active lists.

## Dependencies
This file depends on scheduler internals, completions, cgroups, freezer, NUMA/cpumasks, CPU hotplug, task lifetime references, timer APIs, membarrier/MM switching, tracepoints, and optional block cgroup state.

## Integration Points
- `kthreadd_task` is the global creator for clean kernel-thread context.
- CPU hotplug state `CPUHP_AP_KTHREADS_ONLINE` reaffines preferred kthreads.
- Kthread workers provide a lightweight workqueue-like API used by subsystems needing dedicated kernel-thread context.
- `kthread_use_mm()` integrates kthreads with user address spaces for kernel operations that need an `mm`.

## Risks
- The listed source includes duplicated statements such as a duplicated `return;` in `kthread_affine_node()`, duplicated documentation text, and duplicated `ret = __kthread_cancel_work(work);`; these are subset build/quality signals.
- Creation and stop paths require careful task lifetime handling; `kthread_stop()` takes a task reference and waits for `exited`.
- Worker cancellation and delayed timers intentionally drop/reacquire locks; misuse can race with worker destruction.
- Affinity updates must avoid per-CPU threads and `PF_NO_SETAFFINITY` conflicts.
- `kthread_use_mm()`/`unuse_mm()` must preserve membarrier and lazy-TLB ordering.

## Test/Build Signals
- Build with NUMA, CPU hotplug, freezer, block cgroup, and worker users enabled.
- Runtime tests should cover create/wake/stop, park/unpark, CPU-bound creation, preferred affinity updates, queued/delayed/mod/cancel work, worker destruction, and `kthread_use_mm()` paths.
- Compile should verify the duplicated lines observed in this subset.
