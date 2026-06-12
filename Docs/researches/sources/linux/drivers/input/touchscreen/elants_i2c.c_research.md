# Research: sources/linux/drivers/input/touchscreen/elants_i2c.c

## Purpose

This file implements an I2C driver for Elan touchscreens, including EKTH3500 and EKTF3624 variants. It handles power/reset, firmware/bootloader version queries, calibration, firmware update through IAP, event decoding for multiple report formats, sysfs controls, ACPI HID avoidance, and suspend/resume.

## Important APIs/Data Structures

- `struct elants_data` is the central state object with client, input, regulators, reset GPIO, chip ID, firmware/version fields, geometry/resolution, state, IAP mode, sysfs mutex, command completion, response buffer, and DMA-safe packet buffer.
- `elants_i2c_execute_command()` sends read-style commands and validates response headers with retries.
- `elants_i2c_initialize()` performs software reset, fastboot, hello/recovery detection, version queries, and chip-specific geometry queries.
- `elants_i2c_fw_update()` loads `elants_i2c_%04x.bin` firmware and writes pages through IAP.
- `elants_i2c_irq()` handles recalibration completions, queue headers, wait packets, and touch event batches.
- Sysfs attributes expose calibration, firmware update, IAP mode, calibration count, and version fields.

## Control Flow

Probe first refuses ACPI devices that should bind to i2c-hid, checks I2C functionality, allocates state, obtains regulators and reset GPIO, powers on if reset is available, verifies an I2C response at the address, initializes the controller, allocates and configures the MT input device, registers input, determines IRQ trigger flags, and requests a threaded IRQ. Initialization resets, sends fastboot, waits for hello or recovery packets, queries hardware/bootcode/firmware/test versions, and queries either EKTH or EKTF geometry. IRQ handling reads a DMA-safe packet, handles recalibration completion when waiting for ReK, parses queue headers in normal state, validates report counts and lengths, and calls `elants_i2c_event()` for each report. Event parsing verifies checksum and report type before reporting MT slots with position, pressure, major width, and tool type. Sysfs update disables IRQ around IAP entry/page writes/reinitialize and recalibrates after success. Suspend disables IRQ, then either leaves wake-capable devices idle, sends a sleep command when power is kept, or powers off; resume wakes/resets, sends active command, or powers on and reinitializes before enabling IRQ.

## Dependencies

- I2C raw transfers and DMA-safe receive.
- Regulator supplies `vcc33` and `vccio`; reset GPIO when the driver owns power.
- Firmware loader for IAP update blobs.
- Input MT and touchscreen-property helpers.
- ACPI and OF match data for supported chips.

## Integration Points

- Sysfs group `elants_i2c_groups` gives userspace calibration and firmware-update entry points.
- Firmware filenames are derived from hardware version.
- ACPI probing avoids devices exposing the I2C-HID DSM so the generic HID stack can bind.
- Platform firmware can omit reset GPIO; then power is assumed externally controlled and suspend uses commands instead.

## Risks

- Firmware update is high risk: it depends on correct firmware size, optional remark-ID validation, IRQ exclusion, IAP acknowledgements, and successful reinitialization.
- Recovery mode changes allowable operations; suspend returns busy when not operational.
- The event parser supports old and new EKTF3624 formats with different pressure/width interpretation.
- Power ownership differs depending on reset GPIO presence, making PM behavior platform-sensitive.
- Checksum failures warn and drop event handling for that packet.

## Test/Build Signals

- Build signal: `module_i2c_driver(elants_i2c_driver)` registers with sysfs groups, ACPI, OF, and PM hooks.
- Probe signal: reset/fastboot/hello plus version and geometry queries should complete or mark recovery mode.
- Runtime signal: queue headers `0x62`, `0x63`, or `0x66` should produce MT events with up to ten contacts.
- Sysfs signal: `calibrate`, `update_fw`, `iap_mode`, `calibration_count`, and version files exercise command, completion, and firmware paths.
- PM signal: suspend/resume should preserve IRQ balance and restore normal state.
