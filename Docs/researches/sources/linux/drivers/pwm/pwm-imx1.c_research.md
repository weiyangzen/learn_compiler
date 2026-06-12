# Research: sources/linux/drivers/pwm/pwm-imx1.c

## Purpose
Legacy i.MX1/i.MX21 PWM driver for a single channel. It preserves bootloader-programmed period setup and only adjusts the sample register to approximate requested duty ratio.

## Important APIs/Data Structures
- `struct pwm_imx1_chip` stores IPG and peripheral clocks plus MMIO base.
- Register macros cover `MX1_PWMC`, `MX1_PWMS`, `MX1_PWMP`, and enable bit `MX1_PWMC_EN`.
- PWM op is `.apply`; helper functions handle clock enable/disable, config, enable, and disable.

## Control Flow
Probe allocates a one-channel chip, gets `ipg` and `per` clocks, maps MMIO, sets ops, and registers with devm. Apply rejects inverted polarity, disables if requested and previously enabled, otherwise writes sample value based on `PWMP * duty / period`, and enables clocks/control bit on transition from disabled to enabled.

## Dependencies
Depends on platform MMIO resources, two named clocks, OF compatible `fsl,imx1-pwm`, and PWM core.

## Integration Points
Integrates as platform driver `pwm-imx1`. It is typically used by simple consumers such as backlights where exact frequency programming is less critical.

## Risks
The driver does not program prescaler or period, relying on prior firmware setup. No `.get_state` exists. Only normal polarity is supported. Duty write uses `max - p`, matching hardware semantics but potentially surprising if compared with newer i.MX drivers.

## Test/Build Signals
Build with i.MX PWM support and clock framework. Runtime validation should verify clock error paths, normal-polarity enforcement, duty scaling against existing PWMP, and enable/disable clock balance.
