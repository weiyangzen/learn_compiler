# Research: sources/linux/drivers/gpio/gpio-zynqmp-modepin.c

## Purpose

This file exposes the four ZynqMP boot mode pins as GPIO lines. The pins are controlled through ZynqMP firmware bootmode read/write calls rather than direct MMIO, allowing software to read input state, drive output state, and change direction bits for PS_MODE configuration.

## Important APIs/Data Structures

The driver allocates a plain `struct gpio_chip` and configures four lines via `MODE_PINS`. GPIO callbacks are `modepin_gpio_get_value`, `modepin_gpio_set_value`, `modepin_gpio_dir_in`, and `modepin_gpio_dir_out`. Firmware dependencies are `zynqmp_pm_bootmode_read` and `zynqmp_pm_bootmode_write`.

## Control Flow

Probe allocates a gpio chip, fills label, parent, owner, dynamic base, four-line count, and callbacks, then registers it with `devm_gpiochip_add_data`. Get reads the bootmode register through firmware and chooses either output bits or input bits based on the direction bits. Set reads the current bootmode register, marks the pin as output, updates the corresponding output bit, and writes the register back. Direction input clears the direction bit; direction output delegates to set.

## Dependencies

The driver depends on platform devices, OF matching, gpiolib, ZynqMP firmware APIs, and basic kernel allocation helpers. It does not use direct MMIO despite including I/O headers.

## Integration Points

It matches `"xlnx,zynqmp-gpio-modepin"`. GPIO consumers see a four-line chip named after the device. The integration boundary to hardware is the platform firmware, so the firmware driver must be available and permit bootmode access.

## Risks

Every operation performs firmware calls and may fail if firmware denies access or is unavailable. The get path validates pin index, but set relies on gpiolib's range checking. Direction and value share bitfields in one bootmode register, so read-modify-write races are possible if other firmware clients modify the same register concurrently.

## Test/Build Signals

Build signals include `MODULE_DEVICE_TABLE(of, modepin_platform_id)`, `module_platform_driver(modepin_platform_driver)`, and `MODULE_DESCRIPTION("ZynqMP Boot PS_MODE Configuration")`. Runtime checks should cover four-line registration, firmware read/write error propagation, direction input/output bit manipulation, and value reads from the correct input or output bit range.
