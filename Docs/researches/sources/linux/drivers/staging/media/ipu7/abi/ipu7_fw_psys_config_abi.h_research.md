# Research: sources/linux/drivers/staging/media/ipu7/abi/ipu7_fw_psys_config_abi.h

## Purpose
This header defines the firmware configuration block for the IPU7 processing system.

## Important APIs/Data Structures
- `struct ipu7_psys_config` contains debug manifest use, timeout, compression support, logger config, watchdog config, a PSYS debug bitmask, and padding.

## Control Flow
There is no local control flow. A PSYS boot/config path would allocate this structure, initialize fields, sync it for DMA, and pass its address as subsystem boot config.

## Dependencies
- Includes `<linux/types.h>`.
- Includes `ipu7_fw_boot_abi.h` for `ia_gofo_logger_config`.
- Includes `ipu7_fw_config_abi.h` for `ipu7_wdt_abi`.

## Integration Points
This structure parallels the ISYS config ABI and is intended for PSYS firmware boot through the same boot/syscom infrastructure in `ipu7-boot.c`.

## Risks
Compression/debug flags alter firmware behavior and must match supported firmware capabilities. Padding and field order are ABI-visible and should not be changed casually.

## Test/Build Signals
Compile coverage validates the type. Runtime PSYS boot and graph/task messaging would be the meaningful validation signal.
