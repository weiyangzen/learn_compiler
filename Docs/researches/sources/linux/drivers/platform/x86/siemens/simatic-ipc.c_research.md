# Research: sources/linux/drivers/platform/x86/siemens/simatic-ipc.c

## Purpose
`simatic-ipc.c` is the central identification and platform-device spawning driver for Siemens SIMATIC IPC systems. It reads the station ID from DMI, maps it to supported LED, watchdog, and battery modes, requests helper modules, and creates platform devices for the specialized drivers.

## Important APIs/Data Structures
`device_modes[]` maps SIMATIC station IDs to LED, watchdog, battery mode values, and up to two extra module names. `platform_data` is a shared `struct simatic_ipc_platform` whose `devmode` is set before each platform-device registration. Global platform-device pointers track LED, watchdog, and battery children.

## Control Flow
`simatic_ipc_init_module()` first requires Siemens DMI vendor match, then uses `dmi_walk(simatic_ipc_find_dmi_entry_helper, &station_id)` to find the station ID. It requests extra modules for the station and calls `register_platform_devices()`. That function selects mode values, chooses child platform-device names based on mode, registers battery, LED, and watchdog children, and warns for unsupported station IDs. Exit unregisters all created children.

## Dependencies
The file depends on DMI, platform-device registration, module auto-loading, and SIMATIC IPC platform-data definitions/helpers from `linux/platform_data/x86/simatic-ipc.h`.

## Integration Points
Child platform-device names connect to Siemens LED, watchdog, and battery drivers, including GPIO-specific battery variants. Extra module requests load board-associated sensors or watchdog drivers such as `emc1403`, `nct6775`, and `w83627hf_wdt`.

## Risks
The single global `platform_data` object is reused for multiple child registrations; platform-device registration copies the data, so the sequence relies on that copy semantics. If an intermediate child registration fails after a prior child succeeded, this function returns without unwinding the earlier child until module exit. New station IDs require precise additions to `device_modes[]`.

## Test/Build Signals
Build requires `SIEMENS_SIMATIC_IPC`. Runtime signals include DMI vendor match, valid station ID discovery, module auto-load attempts, and creation of station-appropriate platform devices such as `simatic-ipc_batt_f7188x`, `simatic-ipc_leds`, or `simatic-ipc_wdt`.
