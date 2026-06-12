# Research: sources/linux/drivers/pwm/pwm-spear.c

## Purpose
This driver exposes the STMicroelectronics SPEAr PWM block as four PWM channels. It programs per-channel prescale, duty, period, and enable registers, and performs an additional master enable step on SPEAr1340-compatible hardware.

## Important APIs and Data Structures
`struct spear_pwm_chip` stores MMIO base and prepared clock. The register helpers compute channel offsets by shifting the hardware PWM number. `spear_pwm_ops` provides only `.apply`, with configuration and enable/disable split into helper functions.

## Control Flow
Probe allocates four channels, maps registers, gets and prepares the clock, and for `st,spear1340-pwm` enables the block-level master control bit. Apply rejects non-normal polarity, disables if requested, otherwise computes a prescaler, period value, and duty value that fit hardware limits, writes registers with the clock enabled, and enables the channel if it was previously disabled.

## Dependencies
The driver depends on platform MMIO, the common clock API, OF matching, 64-bit division helpers, and the PWM core. It does not use runtime PM and manually enables the clock for register access or active output.

## Integration Points
Supported compatibles are `st,spear320-pwm` and `st,spear1340-pwm`. The module alias is `platform:spear-pwm`. SPEAr1340 integration includes `PWMMCR_PWM_ENABLE`, while individual channels still use their own `PWMCR_PWM_ENABLE` bits.

## Risks
Zero duty or too-small periods fail because period and duty registers have minimum value 1. Prescaler search can return `-EINVAL` when requested timings exceed the 14-bit prescaler and 16-bit period/duty limits. There is no `.get_state()`, so the driver cannot report bootloader-programmed state.

## Test and Build Signals
Validation should cover both compatibles, master control on SPEAr1340, edge cases near minimum and maximum period/duty values, and clock enable/disable balance across apply paths.
