# Research: sources/linux/drivers/hwmon/chipcap2.c

## Purpose
This I2C hwmon driver supports Amphenol ChipCap 2 humidity and temperature sensors. It powers the device through an exclusive regulator for each measurement, reads humidity/temperature, optionally exposes programmable humidity alarm thresholds, and uses optional ready/low/high IRQs for completion and alarm notification.

## Important APIs and Data Structures
`struct cc2_data` stores alarm state, a completion, hwmon and I2C devices, regulator, IRQ numbers, and an IRQ processing gate. `struct cc2_rh_alarm_info` tracks low/high alarm latches and visibility. Register constants define command mode, normal mode, EEPROM threshold registers, status bits, response bits, and timing requirements.

Key helpers are `cc2_enable()`, `cc2_disable()`, `cc2_command_mode_start()`, `cc2_read_reg()`, `cc2_write_reg()`, `cc2_measurement()`, `cc2_read()`, `cc2_write()`, and the ready/alarm IRQ handlers.

## Control Flow
Probe verifies plain I2C support, allocates state, obtains an exclusive `vdd` regulator, requests optional named IRQs (`ready`, `low`, `high`), and registers hwmon. Each measurement enables the regulator, waits for automatic conversion via ready IRQ or sleep, reads four bytes, validates status, converts raw humidity or temperature, then disables power.

Threshold reads/writes enter command mode shortly after power-up, access EEPROM registers, and power down. Alarm status reads fetch hysteresis and perform a new measurement before deciding whether a latched low/high IRQ condition remains active. Alarm IRQs call `hwmon_notify_event()` and latch alarm state.

## Dependencies
The driver depends on I2C master receive/write operations, an exclusive regulator named `vdd`, optional firmware IRQ names, completions, hwmon, bitfield helpers, and regulator framework behavior.

## Integration Points
It registers one temperature input and one humidity channel with input, min/max, hysteresis, and alarm attributes. Visibility of humidity alarm/threshold attributes depends on whether the corresponding low/high IRQ was provided. Device matching supports both I2C ids and OF compatibles for CC2D23/25/33/35 variants.

## Risks
Command mode timing is strict and requires power cycling when the startup window is missed. Register access must disable the regulator on all error paths; several early returns in `cc2_command_mode_start()`/`cc2_read_reg()` should be reviewed for balanced power state. Alarm behavior depends on external IRQ wiring. The code treats stale measurement data as `-EBUSY`.

The local source has apparent build hazards: duplicated `switch (type)` in `cc2_read()`, an off-by-one-looking retry condition `i == CC2_CM_RETRIES`, and repeated RAM parity diagnostic check where configuration error was likely intended.

## Test/Build Signals
Build should cover I2C, regulators, completions, IRQ helpers, and hwmon humidity attributes. Runtime tests should verify regulator enable/disable balance, no-IRQ sleep fallback, ready IRQ completion, threshold write/read conversion, alarm notification/clear behavior, and stale/error status handling.
