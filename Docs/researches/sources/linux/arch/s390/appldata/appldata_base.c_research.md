# Research: sources/linux/arch/s390/appldata/appldata_base.c

## Purpose
This file implements the shared s390 appldata framework that manages timer-driven record collection, sysctl control surfaces, DIAG 0xDC submission, and registration of record-specific collector modules.

## Important APIs/Data Structures
Key state includes the global sysctl table `appldata_table`, the periodic `vtimer_list appldata_timer`, the ordered workqueue `appldata_wq`, and the `appldata_ops_list` protected by `appldata_ops_mutex`. The exported APIs are `appldata_register_ops()`, `appldata_unregister_ops()`, and `appldata_diag()`. Helper control paths include `appldata_timer_handler()`, `appldata_interval_handler()`, and `appldata_generic_handler()`.

## Control Flow
Initialization in `appldata_init()` creates the virtual timer, sets its callback to queue `appldata_work`, allocates the ordered workqueue, and registers the top-level sysctl directory. When the timer fires, `appldata_timer_function()` queues work; `appldata_work_fn()` walks the registered ops list and runs callbacks for active records. Sysctl writes to `/proc/appldata/timer` and `/proc/appldata/interval` start/stop or retune the virtual timer. Writes to a record-specific sysctl entry go through `appldata_generic_handler()`, which validates that the op is registered, pins the owning module, and issues `APPLDATA_START_INTERVAL_REC` or `APPLDATA_STOP_REC` via `appldata_diag()`. Registration allocates a one-entry sysctl table per collector and publishes it under the appldata directory.

## Dependencies
The file depends on the s390 appldata assembler helper `appldata_asm()`, virtual timer support, proc/sysctl infrastructure, workqueues, module reference counting, and the collector contract from `appldata.h`. It also exports `si_swapinfo`, `nr_threads`, `nr_running`, and `nr_iowait` for the collector modules.

## Integration Points
This is the central coordinator for the memory, OS, and network appldata modules. It also forms the kernel-facing control interface visible under `/proc/appldata/*` and the hypervisor-facing DIAG submission path.

## Risks
Concurrency and lifecycle management are the main risks. The file carefully combines module refcounts, a mutex-protected ops list, and an ordered workqueue so callbacks cannot disappear while active. Mismanaging those references could lead to module unload races or callbacks running against freed buffers. Timer control and DIAG start/stop sequencing also need to remain consistent with z/VM expectations.

## Test/Build Signals
Observable signals include successful creation of `/proc/appldata/timer`, `/proc/appldata/interval`, and per-record entries; successful start/stop of collection; and error logs when DIAG calls fail. `__initcall(appldata_init)` and exported GPL symbols are the key build-time integration points.
