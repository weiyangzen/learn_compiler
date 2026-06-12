# Research: sources/linux/drivers/input/touchscreen/cy8ctmg110_ts.c

## Purpose

This file implements an I2C single-touch driver for the Cypress CY8CTMG110 controller. It controls reset and sleep mode, reads coordinate registers on interrupt, and reports ABS_X/ABS_Y plus BTN_TOUCH.

## Important APIs/Data Structures

- `struct cy8ctmg110` stores the input device, physical path, I2C client, and optional reset GPIO.
- `cy8ctmg110_power()` asserts or deasserts the reset GPIO.
- `cy8ctmg110_write_regs()` and `cy8ctmg110_read_regs()` provide small register write/read helpers over I2C.
- `cy8ctmg110_touch_pos()` reads X1/Y1 through the fingers register and reports touch state and first-contact coordinates.
- `cy8ctmg110_set_sleepmode()` writes the controller wake/sleep timing registers.

## Control Flow

Probe checks I2C functionality, allocates state and input, configures a BUS_I2C device with fixed X/Y ranges, requests the optional reset GPIO asserted, powers the controller on, exits sleep mode, registers a devm shutdown action, requests a threaded IRQ, registers input, and stores client data. The IRQ thread calls `cy8ctmg110_touch_pos()`, which reads nine bytes starting at `CY8CTMG110_TOUCH_X1`; if the fingers byte is zero it reports BTN_TOUCH release, otherwise it reports BTN_TOUCH press and big-endian X/Y coordinates. Suspend enters sleep and asserts reset unless the device may wake; resume deasserts reset and exits sleep.

## Dependencies

- I2C adapter support, including the checked SMBus read-word functionality and raw transfer/send operations.
- GPIO descriptor API for optional reset control.
- Linux input core single-touch ABS and key reporting.
- I2C device ID `cy8ctmg110`; no OF match table is defined in this file.

## Integration Points

- Hardware reset can be platform-provided through the unnamed optional GPIO.
- The interrupt line drives all coordinate reads.
- Input consumers receive a simple single-touch device with fuzz set in the fixed ABS parameter definitions.

## Risks

- `cy8ctmg110_read_regs()` treats any non-negative `i2c_transfer()` result as success, so a partial transfer is not rejected.
- `cy8ctmg110_write_regs()` uses `BUG_ON(len > 5)`, making oversized internal use fatal rather than recoverable.
- Only the first touch coordinate is reported even though the register map has second-touch fields.
- Fixed coordinate limits may not match all panels.

## Test/Build Signals

- Build signal: `module_i2c_driver(cy8ctmg110_driver)` registers the driver.
- Probe signal: reset GPIO acquisition, wake command write, IRQ request, and input registration must all succeed.
- Runtime signal: an IRQ with a nonzero fingers byte should emit BTN_TOUCH down and ABS_X/ABS_Y.
- PM signal: non-wakeup suspend should put the chip into sleep mode and assert reset.
