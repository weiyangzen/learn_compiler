# Research: sources/linux/drivers/pwm/pwm-raspberrypi-poe.c

## Purpose
This driver exposes the Raspberry Pi PoE HAT fan PWM as a Linux PWM chip backed by Raspberry Pi firmware mailbox properties rather than memory-mapped timer registers. It models the firmware PWM as a fixed-period, normal-polarity output where disabling is represented by setting the duty register to zero.

## Important APIs and Data Structures
The private `struct raspberrypi_pwm` stores the `struct rpi_firmware *` handle and the cached 0..255 duty value. `struct raspberrypi_pwm_prop` is the packed little-endian firmware message with register, value, and firmware return code fields. The PWM operations are `raspberrypi_pwm_get_state()` and `raspberrypi_pwm_apply()`, registered through `raspberrypi_pwm_ops`.

## Control Flow
Probe finds the parent firmware node, obtains the firmware handle with `devm_rpi_firmware_get()`, allocates one firmware-defined PWM channel, reads the current duty from `RPI_PWM_CUR_DUTY_REG`, and registers the chip. Applying state rejects periods shorter than `RPI_PWM_PERIOD_NS` and non-normal polarity, maps disabled state to duty 0, scales `state->duty_cycle` into the firmware byte range, skips redundant writes, and sends `RPI_FIRMWARE_SET_POE_HAT_VAL`.

## Dependencies
The driver depends on the PWM core, platform/OF probing, `soc/bcm2835/raspberrypi-firmware.h`, and the firmware PoE PWM binding constant `RASPBERRYPI_FIRMWARE_PWM_NUM`. It does not manage clocks, resets, runtime PM, or MMIO.

## Integration Points
The OF compatible is `raspberrypi,firmware-poe-pwm`. It integrates with the Raspberry Pi firmware property interface using `RPI_FIRMWARE_GET_POE_HAT_VAL` and `RPI_FIRMWARE_SET_POE_HAT_VAL`. Consumers see a normal PWM but are constrained to the fixed 80 us period.

## Risks
The fixed 12.5 kHz period and lack of true disable or inverted polarity can surprise generic PWM consumers. `get_state()` reports from the driver's cached duty value after probe and apply, so external firmware-side changes would not be reflected. Firmware message failures surface as `-EIO` or mailbox errors.

## Test and Build Signals
Build coverage requires the Raspberry Pi firmware support and this platform driver. Runtime signals are successful firmware handle acquisition, initial duty read, and absence of `"Failed to set duty cycle"` or `"Failed to get duty cycle"` errors during PWM consumer activity.
