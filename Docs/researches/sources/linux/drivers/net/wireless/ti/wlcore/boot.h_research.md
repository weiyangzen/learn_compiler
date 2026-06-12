# Research: sources/linux/drivers/net/wireless/ti/wlcore/boot.h

## Purpose
Declares common wlcore boot entry points and defines firmware static-data layout plus boot polling constants.

## Important APIs and Data Structures
- Declares `wlcore_boot_upload_firmware`, `wlcore_boot_upload_nvs`, and `wlcore_boot_run_firmware`.
- Defines `WL1271_NO_SUBBANDS`, `WL1271_NO_POWER_LEVELS`, and `WL1271_FW_VERSION_MAX_LEN`.
- `struct wl1271_static_data` contains MAC address, firmware version string, hardware version, TX power table, and variable private data.
- `INIT_LOOP` and `INIT_LOOP_DELAY` control firmware init-complete polling.
- `WU_COUNTER_PAUSE_VAL` and `WELP_ARM_COMMAND_VAL` are boot sequence constants used by lower-driver boot code.

## Control Flow
The header is declarative. `boot.c` implements the exported functions and uses the static-data/polling constants during firmware startup.

## Dependencies
- Includes `wlcore.h` for `struct wl1271`.
- Firmware static data is extended by lower drivers through `priv[]`, with size controlled by `wl->static_data_priv_len`.

## Integration Points
Lower drivers include this header to invoke common boot steps from chip-specific boot sequences. Static data returned by firmware is parsed by common boot and then handed to lower-driver static-data handlers.

## Risks
- Firmware version string length and static-data layout must match firmware.
- Polling constants tune boot timeout; changing them can create false boot failures or long hangs.
- Variable private data requires lower drivers to set the correct private length before boot.

## Test/Build Signals
- Compile coverage comes from boot code and lower-driver boot callers.
- Runtime validation includes successful firmware version parsing, static-data handling, and init-complete polling.
