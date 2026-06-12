# Research: sources/linux/drivers/accel/qaic/qaic_debugfs.c

## Purpose
Provides QAIC debugfs observability: a persistent boot log buffer plus per-DBC FIFO size and queued-depth files. It also registers the `QAIC_LOGGING` MHI auxiliary channel used to stream firmware boot logs into host memory.

## Important APIs/Data Structures
`struct bootlog_msg` is the recycled MHI receive buffer/work item. `struct bootlog_page` is a linked list of page-sized host buffers that retain log strings. Main entry points are `qaic_debugfs_init()`, `qaic_bootlog_register()`, and `qaic_bootlog_unregister()`, plus the MHI probe/remove and transfer callbacks.

## Control Flow
`qaic_debugfs_init()` attaches `bootlog`, `fifo_size`, and `queued` files under the DRM debugfs root. The MHI probe allocates a workqueue, resets the retained log pages, prepares the MHI channel, and posts a pool of receive buffers. Each completed downlink log buffer is NUL-terminated and queued to `bootlog_log()`, which copies the string into the retained page list and requeues the MHI buffer for more logs.

## Dependencies
Depends on debugfs/seq_file APIs, MHI channel management, PCI-managed allocations, list/mutex/workqueue primitives, and `qaic_data_get_fifo_info()` from `qaic_data.c` for queue-depth reporting.

## Integration Points
Called from `qaic_drv.c` after DRM registration so each exposed accelerator device gets its debugfs tree. The bootlog channel is independent of the control/data channels but shares the same `qaic_device` state and managed PCI allocations.

## Risks
Bootlog retention is bounded only by available pages; a very noisy device can keep growing the list. The worker copies `msg` as a string payload and depends on the callback forcing a trailing NUL. If MHI requeueing fails, buffers are freed and logging capacity degrades silently.

## Test/Build Signals
Compiled only when `CONFIG_DEBUG_FS` is enabled. Runtime signals are the presence of debugfs files, readable boot logs, and changing `queued` counts during execution. `qaic_bootlog_register()` returning nonzero is logged but not fatal during module init.
