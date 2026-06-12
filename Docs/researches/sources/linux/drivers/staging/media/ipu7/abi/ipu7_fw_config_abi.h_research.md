# Research: sources/linux/drivers/staging/media/ipu7/abi/ipu7_fw_config_abi.h

## Purpose
This small ABI header defines generic firmware configuration constants and watchdog timer configuration shared by IPU7 subsystem configs.

## Important APIs/Data Structures
- `IPU_CONFIG_ABI_WDT_TIMER_DISABLED` and `IPU_CONFIG_ABI_CMD_TIMER_DISABLED` define disabled timer values.
- `struct ipu7_wdt_abi` carries two watchdog timer values in microseconds.

## Control Flow
The header has no runtime flow. Host-side subsystem config builders assign these fields before syncing the config buffer for firmware.

## Dependencies
It includes `<linux/types.h>` for fixed-width integer types.

## Integration Points
`ipu7_fw_insys_config_abi.h` and `ipu7_fw_psys_config_abi.h` embed `struct ipu7_wdt_abi` in their subsystem config structures. `ipu7-fw-isys.c` initializes both watchdog fields to zero before boot.

## Risks
Even though the header is small, the field sizes are ABI-visible. Any semantic change to disabled timer values affects subsystem firmware watchdog behavior.

## Test/Build Signals
Compile-time inclusion by subsystem config headers is the primary build signal. Runtime boot success with expected watchdog behavior is the practical validation.
