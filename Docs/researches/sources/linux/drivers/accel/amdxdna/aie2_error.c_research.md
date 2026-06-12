# Research: sources/linux/drivers/accel/amdxdna/aie2_error.c

## Purpose
This file handles asynchronous AIE2 error event registration, decoding, bookkeeping, and exposure for the AMD XDNA driver.

## Important APIs/data structures
- `struct async_event` / `struct async_events`: own per-column async buffers, work items, and DMA addresses.
- AIE-side decoded payload structs: `struct aie_error`, `struct aie_err_info`.
- Lookup tables mapping AIE event IDs to internal error categories for memory/core/shim modules.
- `aie2_error_async_events_alloc()` / `aie2_error_async_events_free()`.
- `aie2_get_array_async_error()`: user-facing retrieval of the last async error snapshot.

## Control flow
Allocation reserves one `ASYNC_BUF_SIZE` buffer per AIE column in a contiguous DMA-capable region, creates an ordered workqueue, initializes one `async_event` per column, and registers each buffer with firmware via `aie2_register_asyn_event_msg()`. When firmware posts an async message, `aie2_error_async_cb()` copies the message header fields from MMIO response space, marks status last with a write barrier, and queues the worker. `aie2_error_worker()` validates the event, dumps and parses the firmware-filled buffer, translates each reported tile/module/event tuple into driver error categories, computes an error-column bitmap, updates `ndev->last_async_err` from the last decoded error, and re-registers the event buffer with firmware so notifications continue. The free path destroys the workqueue and releases the shared DMA buffer.

## Dependencies
- Firmware async message registration from `aie2_message.c`.
- Driver error enums/macros from `amdxdna_error.h`.
- DMA-capable buffer allocation helpers from the message layer.
- Workqueues, DRM logging, and kernel timing helpers.

## Integration points
- Maintains `ndev->last_async_err`, which can be read later through `aie2_get_array_async_error()`.
- Couples directly to firmware-defined async event buffer layout from `aie2_msg_priv.h`.
- Uses one event channel per AIE column, implying a hardware/firmware model where errors are spatially partitioned.

## Risks
- Error decoding tables are effectively firmware protocol knowledge embedded in the driver; firmware/event-ID drift would silently misclassify errors.
- The worker re-registers events after handling them, so failures in that path can permanently stop async error reporting.
- `aie2_error_async_events_free()` temporarily unlocks `dev_lock` around `destroy_workqueue()`, which is safe only if callers obey the intended locking discipline.

## Test/build signals
- The code guards against malformed firmware reports by checking `err_cnt` against the allocated buffer size.
- `ASYNC_BUF_SIZE` is fixed at 8 KiB, making report-size pressure a concrete compatibility signal.
- Runtime logging is extensive, which is useful for bring-up and protocol validation even though no self-test is present here.
