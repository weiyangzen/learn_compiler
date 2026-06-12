# Research: sources/linux/drivers/staging/media/ipu7/abi/ipu7_fw_insys_config_abi.h

## Purpose
This header defines the packed host-to-firmware configuration block for the IPU7 input system firmware.

## Important APIs/Data Structures
- `struct ipu7_insys_config` contains a timeout value, `ia_gofo_logger_config`, and generic `ipu7_wdt_abi` watchdog configuration.

## Control Flow
The host allocates this structure in DMA-visible memory, fills logger and watchdog fields, syncs it, and passes its DMA address as `subsys_config` inside the boot configuration.

## Dependencies
- Includes `ipu7_fw_boot_abi.h` for logger configuration.
- Includes `ipu7_fw_config_abi.h` for watchdog ABI.
- Includes `ipu7_fw_isys_abi.h` for ISYS messaging context used by consumers.

## Integration Points
`ipu7-fw-isys.c` allocates and initializes this struct during `ipu7_fw_isys_init()` before calling `ipu7_boot_init_boot_config()`.

## Risks
The struct is consumed by firmware at boot, so field order and sizes must stay stable. Forgetting to DMA-sync it after initialization can make firmware see stale config values.

## Test/Build Signals
Successful ISYS firmware boot after `ipu7_fw_isys_init()` is the main runtime signal. Build coverage verifies the config type is available to firmware setup code.
