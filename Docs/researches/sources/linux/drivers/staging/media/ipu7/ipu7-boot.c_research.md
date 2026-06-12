# Research: sources/linux/drivers/staging/media/ipu7/ipu7-boot.c

## Purpose
Implements IPU7 firmware boot and shutdown for ISYS/PSYS microcontrollers. It allocates boot/syscom configuration, programs buttress boot registers, resets and starts the uC cell, polls firmware state, and releases boot resources.

## Important APIs/Data Structures
`struct ipu7_boot_context` maps each subsystem to DMEM, control/status, start-address, and code-base registers. Public exports are `ipu7_boot_init_boot_config()`, `ipu7_boot_release_boot_config()`, `ipu7_boot_start_fw()`, `ipu7_boot_stop_fw()`, and `ipu7_boot_get_boot_state()`.

## Control Flow
Boot config initialization allocates DMA memory for `ia_gofo_boot_config` plus syscom queue descriptors, fills version/frequency/subsystem config/syscom fields, allocates aligned queue memory, and points each queue config at its token area. Firmware start resets the cell, writes uninitialized state and boot config DMA address into buttress boot params, starts the cell, then polls until READY or critical/timeout. On success it stores the firmware-provided syscom queue-index MMIO address and logs the messaging version. Firmware stop writes SHUTDOWN_CMD, polls for INACTIVE or critical/timeout, then stops/resets the cell.

## Dependencies
Uses boot ABI, IPU7 bus/device state, buttress registers, DMA helpers, platform register constants, and syscom helpers.

## Integration Points
`ipu7-fw-isys.c` builds ISYS queue configs and calls the boot config/start/stop APIs. The bus device supplies subsystem identity, firmware entry point, MMU-backed DMA allocation, and syscom context.

## Risks
The queue-memory allocation path can leak the boot config if queue allocation fails because it returns directly after boot-config allocation. Boot state polling is timeout-based and depends on exact firmware state values. Register offsets are subsystem-sensitive.

## Test/Build Signals
Exported namespace symbols must link into dependent modules. Runtime signals are boot state transitions to READY, valid syscom queue index offset, message version logging, and clean shutdown to INACTIVE.
