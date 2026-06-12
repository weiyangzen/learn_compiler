# Research: sources/linux/drivers/input/touchscreen/cyttsp5.c

## Purpose

This file implements an I2C/regmap driver for Cypress/Parade TrueTouch Gen5 HID-style touch controllers. It brings the controller out of bootloader mode, exchanges HID output commands, parses touch and button reports, and exposes a multitouch input device with optional capacitive buttons.

## Important APIs/Data Structures

- `struct cyttsp5` is the main device state: command completion, sysinfo, HID descriptor, command/input/response buffers, reset GPIO, input device, regmap, touchscreen properties, and two supplies.
- `struct cyttsp5_sysinfo` stores sensing configuration, button count, key codes, and bit-field descriptors for touch report extraction.
- `cyttsp5_read()` reads HID input frames by first fetching the reported length.
- `cyttsp5_write()` formats HID output/command writes around the device's register-address framing.
- `cyttsp5_handle_irq()` dispatches touch, button, and command-response reports.
- `cyttsp5_startup()` deasserts pending interrupts, launches the app from bootloader, reads the HID descriptor, fills touch field descriptors, and retrieves sysinfo.

## Control Flow

Probe creates regmap, allocates state, enables `vdd` and `vddio`, allocates input, resets the chip through an optional GPIO, requests the threaded IRQ, and runs startup. Startup sends a bootloader launch-app command with CRC, waits for interrupt-driven completion, validates responses, reads the HID descriptor, sets hard-coded report bit layouts, and sends a get-sysinfo command. After optional `linux,keycodes` parsing, input ranges are derived from sysinfo and the input device is registered. During IRQ handling, touch reports call `cyttsp5_mt_attention()`, which extracts contact count and per-contact fields, reports slots, pressure, and major/minor. Button reports call `cyttsp5_btn_attention()`. Command responses are copied into `response_buf` and complete `cmd_done`. Suspend/resume use HID set-power commands unless the device is wake-capable.

## Dependencies

- I2C regmap with 8-bit registers and values.
- CRC-ITU-T helpers for bootloader command validation.
- Regulator framework supplies `vdd` and `vddio`.
- Optional reset GPIO, input MT helpers, and touchscreen property parsing.
- OF compatible `cypress,tt21000` and I2C ID `cyttsp5`.

## Integration Points

- The interrupt path is both data delivery and command-response completion, so command helpers depend on IRQ delivery.
- Device tree may provide `linux,keycodes` for reported capacitive buttons.
- Input ranges, slot count, and pressure range come from HID sysinfo rather than static board data.

## Risks

- The touch report descriptor is not parsed dynamically; `cyttsp5_fill_all_touch()` assumes fixed offsets and sizes.
- Command waits can time out if IRQ routing is wrong or if the controller responds with a different report ID.
- Major/minor scaling divides by physical length fields from sysinfo; invalid zero lengths would be dangerous.
- Suspend ignores return values from `cyttsp5_power_control()`, so PM failures may be silent to callers.

## Test/Build Signals

- Build signal: the file registers `cyttsp5_i2c_driver` through `module_i2c_driver()`.
- Probe signal: startup should successfully launch app, read a HID descriptor of expected size/version, and retrieve sysinfo.
- Runtime signal: touch reports with report ID `0x1` should generate MT slots, position, pressure, and area events.
- PM signal: non-wakeup suspend/resume should receive valid HID set-power responses.
