# Research: sources/linux/drivers/extcon/extcon-max14526.c

## Purpose
This I2C driver supports the Maxim MAX14526 MUIC, detecting USB, charger, OTG host, and MHL states and reporting them through extcon. It also configures the chip's USB data path and detection controls.

## Important APIs and Data Structures
`struct max14526_data` stores the I2C client, extcon device, regmap, regmap fields for device ID/revision and DM/DP switch control, last raw state, and current cable. `enum max14526_muic_modes` combines ID resistance and interrupt-status bits into state values.

## Control Flow
Probe creates regmap and regmap fields, reads vendor/revision ID, allocates/registers extcon, sets AP USB mode by routing DM/DP and enabling detection circuitry, enables interrupts and USB detection, requests a threaded IRQ, and manually wakes the IRQ thread for initial detection. The IRQ sleeps long enough for MUIC status to settle, reads `MAX14526_INT_STAT`, ignores repeated states, clears the previous extcon cable, maps the state to a new extcon cable, publishes it, and stores the state.

## Dependencies
The driver depends on I2C, regmap and regmap fields, extcon provider APIs, interrupts, and PM resume hooks. It matches OF compatible `maxim,max14526` and I2C ID `max14526`.

## Integration Points
It publishes `EXTCON_USB`, `EXTCON_USB_HOST`, `EXTCON_CHG_USB_FAST`, and `EXTCON_DISP_MHL`. Resume triggers a fresh IRQ-thread detection to resynchronize connector state.

## Risks
Probe logs an unrecognized vendor ID with `dev_err_probe()` but does not return immediately, so unsupported IDs may continue initialization. The extcon allocation error path passes a boolean-like `IS_ERR()` value to `dev_err_probe()` instead of `PTR_ERR()`. State decoding assumes the raw interrupt-status byte matches the composed enum constants.

## Test and Build Signals
Build requires I2C, IRQ domain/regmap I2C via Kconfig, and extcon. Runtime signals include detected MUIC ID logs, AP USB mode writes, IRQ-driven state changes, and resynchronization after resume.
