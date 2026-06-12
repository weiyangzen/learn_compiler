# Research: sources/linux/drivers/input/touchscreen/rohm_bu21023.c

## Purpose
`rohm_bu21023.c` supports ROHM BU21023/BU21024 dual-touch resistive controllers over I2C. It initializes the chip lazily on input open, loads controller firmware, performs calibration, reports up to two contacts, and exposes sysfs controls for axis swap/inversion bits.

## Important APIs/Data Structures
`struct rohm_ts_data` stores the I2C client, input device, initialization state, debounce counters for contact-count transitions, current finger count, and `COMMON_SETUP2` flags. `rohm_i2c_burst_read()` performs a two-step locked I2C transfer because the chip requires a stop condition between address write and data read. The driver uses many register constants for position, calibration, interrupts, program loading, and setup. Sysfs attributes `swap_xy`, `inv_x`, and `inv_y` update the cached setup register and write it to hardware when initialized.

## Control Flow
Probe verifies an IRQ and low-level I2C master transfer support, powers off the controller CPU, allocates state and input, configures two direct tracked MT slots, requests a threaded IRQ, and registers input. `rohm_ts_open()` runs `rohm_ts_device_init()` on first open; that routine releases analog reset, programs panel/setup defaults, loads `bu21023.bin`, seeds calibration registers, force-calibrates, configures interrupt masks and error masks, and powers the CPU on. `rohm_ts_soft_irq()` masks and clears interrupts, reads position/gesture registers, filters touch-count transitions through threshold counters, assigns slots, reports contacts, and invokes manual calibration if the controller requests it. Close powers the controller off and marks state uninitialized.

## Dependencies
The driver depends on raw I2C transfers, SMBus byte and block writes, firmware loading, threaded IRQs, and the input MT core. It uses the input device mutex to serialize sysfs setup changes with initialization state. The firmware file name is fixed as `bu21023.bin`.

## Integration Points
It registers as I2C driver `bu21023_ts` with an I2C device table and sysfs groups. Input integration reports only ABS_MT_POSITION_X/Y for two contacts with fixed default axis ranges. Firmware integration uses the kernel firmware loader. Board integration must provide the I2C device and IRQ; this file has no OF table.

## Risks
The initialization path is long and mostly sequential; a single I2C failure aborts open. Firmware load retries are limited and require a specific interrupt status. Manual calibration can restore old registers and return `-EBUSY` after repeated failures. Contact-count hysteresis may delay reports, especially after transitions between zero, one, and two contacts. Axis sysfs settings persist only in driver state and are rewritten on initialization, not stored in hardware across close/open.

## Test/Build Signals
Build should include BU21023 touchscreen support and firmware loader support. Runtime checks should include successful retrieval of `bu21023.bin`, input open initialization, two-finger tracking stability, calibration-request handling, sysfs axis flag writes before and after open, IRQ masking/clearing behavior, and close/open cycles that power the controller down and reinitialize cleanly.
