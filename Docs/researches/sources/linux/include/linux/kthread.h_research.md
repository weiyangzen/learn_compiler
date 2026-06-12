# Research: sources/linux/include/linux/kthread.h

## Purpose
This header defines the kernel thread creation/control API and a kthread-backed workqueue-like worker abstraction.

## Important APIs/Data Structures
Thread APIs include `tsk_is_kthread()`, `kthread_create_on_node()`, `kthread_create()`, `kthread_create_on_cpu()`, `kthread_run()`, `kthread_run_on_cpu()`, bind/affinity helpers, `kthread_stop()`, park/unpark helpers, stop/park predicates, data/function accessors, `kthread_complete_and_exit()`, `kthreadd`, and MM/blkcg association helpers.
Worker APIs use `struct kthread_worker`, `struct kthread_work`, `struct kthread_delayed_work`, initialization macros, create/run helpers, queue/modify/flush/cancel functions, and `kthread_destroy_worker()`.

## Control Flow
Callers create a stopped thread, optionally bind it, then wake it; `kthread_run()` combines create and wake. Thread functions poll stop/park/freezer predicates and exit through return or completion helpers. Worker users initialize work items, queue them to a worker thread, and flush/cancel/destroy as needed.

## Dependencies
It depends on scheduler/task structures, errno helpers, cpumasks, completions, timers, raw spinlocks, lists, memory contexts, cgroups, and optional block cgroup support.

## Integration Points
Kthreads power kernel daemons, per-CPU workers, delayed work processing, freezer-aware threads, housekeeping updates, MM borrowing via `kthread_use_mm()`, and block-cgroup attribution.

## Risks
Thread stop/park protocols require cooperation from the thread function. CPU-bound naming has format restrictions. Queued work lifetime must outlive execution or cancellation. Borrowing an mm must be balanced with `kthread_unuse_mm()`.

## Test/Build Signals
Tests should cover create/wake/stop, CPU binding, park/unpark, freezable stop, worker queue/flush/cancel/delay, destroy cleanup, mm use/unuse, and blkcg association with and without `CONFIG_BLK_CGROUP`.
