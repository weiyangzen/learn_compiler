# Research: sources/linux/drivers/input/touchscreen/goodix.h

## Purpose
`goodix.h` is the shared private interface for the classic Goodix touchscreen driver and its firmware-upload companion. It centralizes register addresses, request codes, configuration limits, common state, chip metadata, and helper prototypes.

## Important APIs/Data Structures
The core data structure is `struct goodix_ts_data`, which carries the I2C client, input devices, touchscreen properties, regulators, GPIOs, chip descriptor, firmware/config state, IRQ behavior, parsed chip ID/version, key map, main-clock buffer, and backup-reference buffer. `struct goodix_chip_data` describes per-family config address, config length, config validation, and checksum update hooks. `enum goodix_irq_pin_access_method` records whether the interrupt pin can be driven through normal GPIOs, ACPI GPIO mapping, ACPI methods, or not at all.

## Control Flow
This header does not implement control flow, but it defines the state transitions used by the C files. Probe fills `goodix_ts_data`, selects `goodix_chip_data`, and later calls the declared I2C/config/reset helpers. Firmware upload uses the same state to determine whether firmware is needed, respond to request registers, update main clock data, and preserve backup reference calibration.

## Dependencies
The header includes Linux GPIO consumer, I2C, input, multitouch, touchscreen, and regulator headers because the shared state embeds those kernel objects directly.

## Integration Points
`goodix.c` implements the I2C, reset, interrupt sync, and config helpers declared here. `goodix_fwupload.c` implements `goodix_firmware_check()`, `goodix_handle_fw_request()`, and `goodix_save_bak_ref()`. Register constants such as `GOODIX_REG_REQUEST`, `GOODIX_REG_COMMAND`, `GOODIX_READ_COOR_ADDR`, and `GOODIX_REG_BAK_REF` define the contract between those files.

## Risks
Changing field layout or register constants affects both the event driver and firmware upload path. `GOODIX_CONFIG_MAX_LENGTH`, key limits, and main-clock sizes bound stack and device buffers; mismatches with chip firmware would cause invalid config, truncated writes, or invalid backup-reference sizing.

## Test/Build Signals
The header has include guards and no module registration. Successful build is demonstrated indirectly by both classic Goodix source files compiling against the shared declarations without duplicate prototypes or missing register symbols.
