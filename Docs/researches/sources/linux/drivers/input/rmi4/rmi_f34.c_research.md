# Research: sources/linux/drivers/input/rmi4/rmi_f34.c

## Purpose
Implements Synaptics RMI4 Function 34 firmware update support, including legacy bootloader v5 flashing, sysfs firmware-update attributes, and handoff to the v7+ implementation in `rmi_f34v7.c`.

## Important APIs/Data Structures
Uses `struct f34_data` from `rmi_f34.h`, especially the v5 fields for block size, firmware/config block counts, command completion, and flash mutex. Sysfs attributes expose `bootloader_id`, `configuration_id`, `update_fw`, and `update_fw_status`. Important functions include `rmi_f34_command()`, `rmi_f34_update_firmware()`, `rmi_firmware_update()`, `rmi_f34v5_probe()`, and `rmi_f34_probe()`.

## Control Flow
Probe allocates `f34_data` and selects v5 or v7 probing based on function version. V5 probe reads query registers, records bootloader ID, block sizing, config ID, and initializes synchronization. A sysfs write to `update_fw` requests firmware, enters flash mode, disables IRQs, frees and reprobes function containers, verifies bootloader mode, performs v5 or v7 reflash, resets/reprobes again, and re-enables the sensor when appropriate. Attention completes pending v5 or v7 command completions when flash command status becomes idle.

## Dependencies
Depends on firmware loading, sysfs, RMI core scan/probe/init/reset helpers, RMI read/write helpers, completions, mutex guards, and the v7 functions declared in `rmi_f34.h`.

## Integration Points
The handler `rmi_f34_handler` binds function `0x34`. The RMI driver data stores `f34_container`, `bootloader_mode`, `pdt_props`, and `f01_container` used during updates. `rmi_f34_create_sysfs()` and `rmi_f34_remove_sysfs()` let the core attach update attributes to the RMI device.

## Risks
Firmware flashing tears down and rebuilds the RMI function list multiple times; partial failures can leave the device in bootloader mode or with IRQs disabled. The v5 image validation requires exact block-size matches and config data when firmware data is present. The source snapshot contains duplicated `if (config_size)` text, worth compile review.

## Test/Build Signals
Build signals include `rmi_f34_handler`, `rmi_f34_create_sysfs()`, and references to `rmi_f34v7_*` helpers. Runtime tests should cover sysfs attribute creation, v5 image size rejection, update progress/status reporting, command timeout behavior, IRQ teardown/reprobe, and recovery after failed firmware update.
