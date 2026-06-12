# Research: sources/linux/drivers/accel/qaic/qaic_data.c

## Purpose
Owns the QAIC data path: GEM buffer allocation/import, slice-to-DMA-request translation, enqueueing work into DBC hardware FIFOs, completion handling, wait/perf ioctls, and DBC teardown/reset cleanup.

## Important APIs/Data Structures
`struct dbc_req`/`struct dbc_rsp` define the queue element formats consumed by hardware. `struct qaic_bo` slices are represented by `struct bo_slice`, whose `reqs[]` array is pre-encoded once at attach time. Public ioctls include `qaic_create_bo_ioctl()`, `qaic_mmap_bo_ioctl()`, `qaic_attach_slice_bo_ioctl()`, `qaic_execute_bo_ioctl()`, `qaic_partial_execute_bo_ioctl()`, `qaic_wait_bo_ioctl()`, `qaic_perf_stats_bo_ioctl()`, and `qaic_detach_slice_bo_ioctl()`. DBC lifecycle helpers include `disable_dbc()`, `enable_dbc()`, `wakeup_dbc()`, `release_dbc()`, `qaic_dbc_enter_ssr()`, and `qaic_dbc_exit_ssr()`.

## Control Flow
Buffer creation allocates a GEM object plus backing pages/SG table. Slice attach validates semaphore/doorbell fields, maps the BO for DMA, clones relevant SG ranges, and precomputes hardware requests for each slice. Execute ioctls validate user ownership of the target DBC, copy slice requests into the DBC request FIFO, write the new tail pointer, and optionally schedule polling. Completion is driven by `dbc_irq_handler()` and `dbc_irq_threaded_fn()`, which drain the response FIFO, count slice completions per BO, complete waiters, and release GEM references. Detach/reset paths flush `xfer_list`, undo DMA mappings, and restore BO state.

## Dependencies
Uses DRM GEM/private and PRIME import APIs, DMA-buf attachments, PCI DMA mapping, SG helpers, SRCU, completions, waitqueues, interrupts, and workqueues. It relies on control-plane ownership established in `qaic_control.c` and SSR/sysfs state changes from `qaic_ssr.c` and `qaic_sysfs.c`.

## Integration Points
This is the execution backend for nearly every non-manage QAIC ioctl registered in `qaic_drv.c`. Debugfs queries call `qaic_data_get_fifo_info()` to expose FIFO depth. SSR entry/exit uses `qaic_dbc_enter_ssr()` and `qaic_dbc_exit_ssr()` to fence off a crashed DBC. Power management checks in `qaic_drv.c` infer datapath idleness from DBC transfer lists managed here.

## Risks
The queueing model is stateful and per-DBC; stale ownership or mismatched teardown can strand hardware queues or BO references. Partial execution rewrites the final DMA request in-place and depends on careful size arithmetic. Interrupt mitigation mixes IRQ disabling with polling and repeated FIFO reads, so missed wakeups or reset races can leak queued BOs or leave waiters blocked without the explicit cleanup paths.

## Test/Build Signals
Built as part of the QAIC driver and surfaced through all BO-related QAIC ioctls. Module parameters `wait_exec_default_timeout_ms` and `datapath_poll_interval_us` control observable behavior. Strong runtime signals are successful create/attach/execute/wait sequences, expected `-EPERM`/`-EPIPE` ownership and SSR failures, and populated perf statistics after completion.
