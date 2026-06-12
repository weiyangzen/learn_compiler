# Research: sources/linux/drivers/accel/habanalabs/common/state_dump.c

## Purpose
This file builds a textual state dump for synchronization objects, monitor objects, and engine fences, then publishes that dump through debugfs. It is a generic formatter over ASIC-provided `state_dump_specs`.

## Important APIs and Data Structures
- `hl_state_dump`: top-level entry point that produces the dump.
- `hl_snprintf_resize`, `resize_to_fit`: generic vmalloc-backed string builder used throughout the file.
- `hl_format_as_binary`, `hl_sync_engine_to_string`, `hl_print_resize_sync_engine`: formatting helpers.
- `hl_state_dump_get_sync_name`, `hl_state_dump_get_monitor_name`: name-resolution helpers using hash tables stored in `hdev->state_dump_specs`.
- `hl_state_dump_print_syncs`, `hl_state_dump_print_monitors`, `hl_state_dump_print_fences`: top-level section emitters.
- `hl_state_dump_free_sync_to_engine_map`: cleanup helper for the temporary sync-to-engine hash map.
- Core state lives in `struct hl_state_dump_specs`, which provides property arrays (`props`), optional block names, and ASIC callbacks in `funcs`.

## Control Flow
- `hl_state_dump` starts an expandable vmalloc buffer with a timestamp header, then appends sync-object data, monitor data, and fence data in sequence. On success it passes the buffer to `hl_debugfs_set_state_dump`; on error it frees the buffer.
- `hl_snprintf_resize` writes formatted text into the current buffer, checks whether the content fit, grows the buffer with `resize_to_fit` if needed, and retries the print.
- Sync dumping begins by allocating a temporary `hl_sync_to_engine_map` and populating it through `sds->funcs.gen_sync_to_engine_map`. It then iterates each sync-manager block, reads all sync objects from MMIO, and prints only nonzero ones.
- For each active sync object, the formatter prints the numeric ID, optional symbolic name, current value, and if available the engine mapping resolved from the temporary hash table.
- Monitor dumping reads every monitor object for each sync-manager block into a vmalloc array, filters with `sds->funcs.monitor_valid`, and prints each active monitor through the ASIC callback `print_single_monitor`.
- Fence dumping uses `SP_*` layout properties to iterate TPC, MME, and DMA engines, and calls `sds->funcs.print_fences_single_engine` for each one.
- Section helpers consistently allocate temporary arrays, print block labels if `sync_namager_names` exists, and free temporary memory before returning.

## Dependencies
- Includes `<linux/vmalloc.h>`, the common driver header, and the userspace ABI header `uapi/drm/habanalabs_accel.h`.
- Uses MMIO reads through `RREG32`, Linux hash tables, vmalloc/vfree, and kernel time utilities.
- Relies heavily on `hdev->state_dump_specs` callbacks and numeric properties to interpret hardware layout.
- Integrates with debugfs through `hl_debugfs_set_state_dump`.

## Integration Points
- This is the generic state-dump backend; ASIC-specific code must populate the `state_dump_specs.props`, object-name hash tables, and callback table before this file can work.
- The emitted buffer is consumed by the debugfs layer rather than returned directly to userspace here.
- The helper `hl_state_dump_get_monitor_name` is not used within this file, implying other monitor-formatting callbacks may call it.

## Risks
- The entire implementation trusts `state_dump_specs.props` to contain sane counts and offsets. A bad ASIC descriptor can drive invalid MMIO reads or oversized allocations.
- `hl_state_dump_print_monitors_single_block` ignores the return value of the trailing newline `hl_snprintf_resize`, so an allocation failure there would be dropped.
- `hl_state_dump` hands the allocated buffer to `hl_debugfs_set_state_dump` and does not free it on success; ownership must transfer correctly in that function.
- The code prints only nonzero sync objects and callback-validated monitors, so subtle inactive-state bugs will not appear in dumps by design.

## Test/Build Signals
- Build success depends on `struct hl_state_dump_specs` and its callbacks matching the expectations in this file.
- Runtime validation signals include `-ENOMEM` from vmalloc paths and any errors returned by ASIC callbacks such as `gen_sync_to_engine_map` or `print_fences_single_engine`.
- Effective testing requires hardware or a strong MMIO/mock layer because all substantive output comes from device registers and ASIC-specific callbacks.
