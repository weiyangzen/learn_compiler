# Research: sources/linux/drivers/pwm/pwm-adp5585.c

## Purpose
This driver exposes the PWM function in Analog Devices ADP5585 and ADP5589 MFD devices as a one-channel PWM provider.

## Important APIs/Data Structures
- `struct adp5585_pwm_chip` describes variant register offsets.
- `struct adp5585_pwm` stores the parent regmap, variant info, and extension config register.
- `.request` and `.free` mux the R3 pin between PWM output and GPIO.
- `.apply` writes off/on counters and enables continuous PWM mode.
- `.get_state` reads the off/on counters and enable bit.

## Control Flow
Probe obtains the parent `adp5585_dev`, allocates one PWM, copies the parent firmware node, picks variant register data from the platform ID table, and registers the chip. Request switches the shared pin to PWM output. Apply disables by clearing `ADP5585_PWM_EN`, rejects inverted polarity and too-short periods, clamps period/duty to hardware range, writes little-endian 16-bit off/on times, and enables PWM. Free restores the pin to GPIO4.

## Dependencies
The driver depends on the ADP5585 MFD core for `struct adp5585_dev`, regmap access, register definitions, and platform child creation. It also uses the PWM framework and platform ID matching.

## Integration Points
It is a platform driver named `adp5585-pwm` with IDs for both `adp5585-pwm` and `adp5589-pwm`. PWM consumers bind through the MFD child device's firmware node.

## Risks
Only normal polarity is supported. The hardware period is limited by a 1 MHz oscillator and 16-bit on/off counters. Disabling immediately drives the output low. The request/free pin mux means concurrent GPIO and PWM use must be serialized by the framework and MFD model.

## Test/Build Signals
Build requires `CONFIG_PWM_ADP5585` and `MFD_ADP5585`. Runtime checks should cover request/free pin mux writes, disabled output, minimum period rejection, ADP5585 versus ADP5589 register offsets, and `get_state()` recovering the programmed on/off counts.
