# Research: sources/linux/sound/soc/intel/avs/utils.c

## Purpose
`utils.c` provides shared AVS utility logic for firmware module metadata lookup, per-module instance ID allocation, module-info refresh/free, and firmware file caching. It centralizes resource bookkeeping used by path creation, probe creation, and firmware loading.

## Important APIs/data structures
- Module lookup APIs: `avs_get_module_entry()`, `avs_get_module_id_entry()`, and `avs_get_module_id()`.
- Instance allocation APIs: `avs_module_id_alloc()`, `avs_module_id_free()`, and `avs_is_module_ida_empty()`.
- Module metadata lifecycle APIs: `avs_module_info_init()` and `avs_module_info_free()`.
- Firmware cache APIs: `avs_request_firmware()`, `avs_release_last_firmware()`, and `avs_release_firmwares()`.
- Internal state includes `adev->mods_info`, `adev->mod_idas`, `adev->modres_mutex`, and `adev->fw_list`.

## Control flow
- Lookup helpers lock `modres_mutex`, linearly scan firmware-provided module info by UUID or module ID, copy the matching entry to the caller, and unlock.
- `avs_module_info_init()` fetches a fresh module-info payload from firmware, allocates or preserves per-module IDA objects depending on `purge`, swaps `adev->mods_info`, and leaves the payload owned by the device.
- `avs_module_id_alloc()` resolves the module entry, computes the maximum instance ID from `instance_max_count`, and allocates an ID from the corresponding IDA.
- `avs_module_id_free()` resolves the entry and returns a previously allocated instance ID.
- `avs_request_firmware()` first searches the cached firmware list by name; on miss it allocates an entry, duplicates the name, calls `request_firmware()`, stores the result, and returns a stable firmware pointer.
- Firmware release helpers remove either the most recent cached firmware or all cached firmware entries and call `release_firmware()`.

## Dependencies
- Depends on Linux firmware, kfifo-related includes, IDA allocation, lists, mutexes, and allocation helpers.
- Depends on `avs.h` for device state and firmware cache entry types.
- Depends on `messages.h` for module metadata structs and `avs_ipc_get_modules_info()`.

## Integration points
- `path.c` resolves module IDs before creating module instances and indirectly depends on IDA allocation through DSP module helpers.
- `probes.c` resolves the probe module entry/ID to create and delete the debug probe module.
- Firmware load paths use the caching helpers to keep firmware blobs resident across runtime suspend/resume.
- Module info is initialized after firmware is loaded and before topology paths can create modules.

## Risks
- Module info refresh with `purge=false` preserves existing IDAs by index, so firmware module ordering changes can misassociate allocation state.
- `avs_release_last_firmware()` assumes the firmware list is nonempty.
- Firmware caching intentionally ignores filesystem changes after first load; this is desired for runtime PM but can surprise live-update workflows.
- Linear scans are simple but depend on small module counts; very large firmware module tables would make lookups costlier.

## Test/build signals
- Module creation tests validate UUID-to-ID lookup and instance ID allocation/free balance.
- Firmware load/unload tests should show cached firmware reuse and no leaks on driver removal.
- Refresh tests with `purge=true` and `purge=false` validate IDA preservation/destruction behavior.
- Error-path tests should cover invalid module IDs, allocation failures, and failed `request_firmware()`.
