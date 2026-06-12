# Research: sources/linux/drivers/staging/media/ipu7/ipu7-boot.h

## Purpose
Declares the IPU7 firmware boot lifecycle API shared with subsystem drivers.

## Important APIs/Data Structures
`FW_QUEUE_CONFIG_SIZE(num_queues)` computes the allocation size for host-side `syscom_queue_config` arrays. Function prototypes cover boot config allocation/release, firmware start/stop, and boot state readback.

## Control Flow
No control flow is implemented here. Callers initialize queue configs, pass them to `ipu7_boot_init_boot_config()`, then call start/stop around firmware use.

## Dependencies
Includes Linux types and forward-declares `ipu7_bus_device` and `syscom_queue_config`.

## Integration Points
Used by `ipu7-fw-isys.c` and implemented by `ipu7-boot.c`. It abstracts buttress boot register programming and DMA-backed boot configuration from higher-level firmware clients.

## Risks
The size macro assumes a flat array of `struct syscom_queue_config`; callers must pass the same queue count to allocation and initialization.

## Test/Build Signals
Compile/link validation occurs when ISYS or PSYS code uses the boot exports. Runtime validation is visible through successful firmware open/close paths.
