# Research: sources/linux/drivers/soundwire/amd_init.c

## Purpose
This file is the AMD SoundWire initialization library. It creates platform devices for enabled AMD SoundWire manager links, enables shared ACP pads, starts each manager, and provides a helper to collect discovered SoundWire slave pointers for higher-level AMD ACP code.

## Important APIs and Data Structures
- `struct sdw_amd_res` supplies ACP resources, MMIO base, ACPI handle, link mask, link count, revision, parent device, and shared lock through `<linux/soundwire/sdw_amd.h>`.
- `struct sdw_amd_ctx` stores registered manager platform devices, link mask, count, and discovered peripherals.
- `struct acp_sdw_pdata` is passed as platform data to each `"amd_sdw_manager"` child.
- Exported namespace APIs are `sdw_amd_probe()`, `sdw_amd_exit()`, and `sdw_amd_get_slave_info()` in namespace `"SOUNDWIRE_AMD_INIT"`.

## Control Flow
`sdw_amd_probe()` delegates to `sdw_amd_probe_controller()`, which validates resources, fetches the ACPI device, enables SoundWire pads based on the link mask, allocates a context, builds one shared memory resource, and registers a platform device per enabled link. After device creation, `sdw_amd_startup()` retrieves each manager driver's private data and calls `amd_sdw_manager_start()`.

`sdw_amd_exit()` unregisters all created platform devices, frees the peripheral list, and releases the context. `sdw_amd_get_slave_info()` walks each manager bus' slave list twice: first to count slaves, then to allocate and populate the flexible peripheral array.

## Dependencies
This file depends on ACPI, platform-device registration, raw MMIO access, the AMD SoundWire manager driver, and the shared ACP lock. It includes `amd_init.h` for `amd_updatel()` and `amd_sdw_manager_start()`.

## Integration Points
- Creates `"amd_sdw_manager"` platform devices consumed by `amd_manager.c`.
- Uses the parent ACPI fwnode for SoundWire firmware discovery below each manager.
- Exports initialization and slave-discovery helpers for AMD ACP parent drivers.
- Programs ACP pad registers before child managers touch link registers.

## Risks
- The `sdw_res` allocation uses cleanup semantics but the same resource pointer is supplied to multiple platform devices; this is safe only because `platform_device_register_full()` copies resources.
- `sdw_pdata` and `pdevinfo` are stack arrays; this relies on platform-device registration copying platform data.
- If one child registration fails, cleanup only unregisters earlier enabled links; partially initialized external state such as pad programming remains.
- `sdw_amd_get_slave_info()` allocates a new peripheral array without first freeing an existing one, so repeated calls can leak the previous allocation.

## Test and Build Signals
- Build requires `CONFIG_SOUNDWIRE_AMD` and imports of the `"SOUNDWIRE_AMD_INIT"` namespace by parent users.
- Probe testing should cover link masks `1`, `2`, `3`, and invalid masks.
- Runtime validation should confirm child manager devices are created only for enabled bits and that `sdw_amd_exit()` removes them cleanly.
- Slave-info testing should run after SoundWire enumeration and check that the returned count matches all active manager bus lists.
