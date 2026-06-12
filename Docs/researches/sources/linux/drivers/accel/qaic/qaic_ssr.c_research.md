# Research: sources/linux/drivers/accel/qaic/qaic_ssr.c

## Purpose
Handles QAIC subsystem reset coordination on the `QAIC_SSR` MHI channel, including DBC SSR state transitions, host acknowledgements, crashdump table/data retrieval, and final devcoredump publication.

## Important APIs/Data Structures
`struct ssr_resp` is the reusable response/command buffer for small SSR messages. `struct ssr_crashdump` owns the large managed memory-read buffer. `struct ssr_dump_info` tracks in-progress crashdump downloads, including table pointers, current entry, offsets, and the reusable memory-read request. Public entry points are `qaic_ssr_init()`, `qaic_ssr_register()`, `qaic_ssr_unregister()`, and `qaic_clean_up_ssr()`.

## Control Flow
`qaic_ssr_init()` allocates one managed 64 KiB crashdump buffer per device. On MHI probe, the driver prepares the channel and queues a small receive buffer. `ssr_worker()` handles control messages: `SSR_EVENT` updates DBC state and ACK/NACKs transitions, while `DEBUG_TRANSFER_INFO` accepts a dump transfer and kicks off `mem_read_req()` for the table. `ssr_dump_worker()` processes raw `MEMORY_READ_RSP` chunks, first reconstructing the debug table, then the image payloads, and finally sends `DEBUG_TRANSFER_DONE`. On success, `dbg_xfer_done_rsp()` publishes the dump via `dev_coredumpv()`.

## Dependencies
Uses MHI, workqueues, devcoredump, little-endian helpers, and QAIC-local DBC/state helpers such as `set_dbc_state()`, `qaic_dbc_enter_ssr()`, and `qaic_dbc_exit_ssr()`.

## Integration Points
Registered from `qaic_drv.c` and tightly coupled to `qaic_data.c` DBC ownership. Entering SSR releases the affected DBC so users see the loss of execution context; exiting SSR clears the sentinel and restores the DBC state machine. Device-wide reset cleanup calls `qaic_clean_up_ssr()`.

## Risks
Crashdump transfer is multi-stage and highly stateful: one bad length, mismatched DBC id, or failed MHI queue can force a full SoC reset after only partial capture. The driver permits only one in-flight SSR dump, so overlapping SSR events are NACKed or aborted. Memory ownership is subtle because some buffers are devm/drmm-managed while others are plain kmalloc/vmalloc allocations freed on specific callback paths.

## Test/Build Signals
Runtime signals include DBC state uevents during SSR, MHI-driven dump collection, and a devcoredump artifact on successful crashdump completion. Build success also requires the header/API linkage used by `qaic_drv.c`.
