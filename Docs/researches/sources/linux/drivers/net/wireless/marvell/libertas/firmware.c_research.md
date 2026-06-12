# Research: sources/linux/drivers/net/wireless/marvell/libertas/firmware.c

## Purpose
This file implements Libertas firmware lookup and loading. It supports asynchronous table-driven loading of helper-only or helper-plus-main firmware pairs, a wait helper for async completion, and a deprecated synchronous two-stage loader.

## Important APIs/Data Structures
Public APIs are `lbs_get_firmware_async`, `lbs_wait_for_firmware_load`, and `lbs_get_firmware`. Internal callbacks are `helper_firmware_cb`, `main_firmware_cb`, `load_next_firmware_from_table`, `do_load_firmware`, and `lbs_fw_loaded`.

The code uses `struct lbs_fw_table` entries from `decl.h`, firmware pointers in `struct lbs_private` (`helper_fw`, `fw_table`, `fw_iter`, `fw_model`, `fw_device`, `fw_callback`), and callback type `lbs_fw_cb`.

## Control Flow
Async loading starts in `lbs_get_firmware_async`, which rejects concurrent loads, stores device/model/table/callback state under `driver_lock`, and calls `load_next_firmware_from_table`. Table iteration skips entries whose model does not match and stops at a NULL helper name. For a matching entry, it requests helper firmware asynchronously.

If helper loading fails, iteration continues to the next table entry. If helper loading succeeds and a main firmware name exists, the helper is saved and the main firmware is requested. If main loading fails, iteration continues after releasing any saved helper. On success or final failure, `lbs_fw_loaded` invokes the caller callback, clears `fw_callback`, and wakes waiters. The synchronous loader performs similar model/table iteration with blocking `request_firmware` calls and releases mismatched pairs on failure.

## Dependencies
The file depends on Linux firmware loader APIs, module ownership for `request_firmware_nowait`, Libertas private state from `dev.h`, firmware table declarations from `decl.h`, wait queues, and `driver_lock`.

## Integration Points
Bus-specific Libertas drivers provide firmware tables and call the async or synchronous loader during probe/setup. Their callback receives helper and main firmware pointers and is responsible for using or copying them before release according to the API contract. `lbs_wait_for_firmware_load` lets teardown wait until the async callback has completed.

## Risks
Firmware pointer ownership is subtle: async success calls the user callback and then releases firmware objects in the internal callbacks, so users must not retain raw pointers beyond the callback unless they take their own reference or copy data. Concurrent loads are rejected through `fw_callback`; teardown must wait for it to clear. Table entries must be correctly terminated and model-matched, or loading falls through to `-ENOENT`.

## Test/Build Signals
Build with `CONFIG_FW_LOADER`. Runtime tests should cover helper-only firmware, helper-plus-main firmware, missing helper falling through to later entries, missing main releasing the helper and trying the next pair, concurrent async load returning `-EBUSY`, wait-for-load during removal, and synchronous loader cleanup on partial failure.
