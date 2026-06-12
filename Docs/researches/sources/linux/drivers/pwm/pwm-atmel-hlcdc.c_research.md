# Research: sources/linux/drivers/pwm/pwm-atmel-hlcdc.c

## Purpose
This driver exposes the PWM output embedded in Atmel/Microchip HLCDC display controllers, typically for LCD backlight control.

## Important APIs/Data Structures
- `struct atmel_hlcdc_pwm` stores the parent HLCDC object, current PWM clock, and SoC errata data.
- `struct atmel_hlcdc_pwm_errata` flags slow-clock and divide-by-one restrictions.
- `atmel_hlcdc_pwm_apply()` chooses a clock/prescaler, writes duty/polarity fields, and enables or disables the HLCDC PWM.
- PM ops reapply state across suspend/resume.

## Control Flow
Probe gets parent `struct atmel_hlcdc`, enables the peripheral clock, matches parent-compatible errata, allocates one PWM, registers it, and stores the chip as platform data. Apply chooses slow clock when allowed and sufficient, otherwise system clock; skips forbidden prescaler settings; switches clocks when needed; writes `ATMEL_HLCDC_CFG(6)` fields; and then enables or disables the PWM while polling status.

## Dependencies
The driver depends on the Atmel HLCDC MFD parent, regmap access to HLCDC registers, clock framework operations, OF matching for parent errata, platform driver support, and the PWM core.

## Integration Points
It binds to `atmel,hlcdc-pwm` child devices and uses parent compatibles such as `atmel,at91sam9x5-hlcdc`, `atmel,sama5d3-hlcdc`, and `microchip,sam9x60-hlcdc` to select errata. Consumers normally reference the child PWM from device tree.

## Risks
The duty register is only 8 bits and cannot represent a full-period duty cycle exactly; values above 255/256 are clamped. Clock switching and errata handling are sensitive to parent IP revisions. The driver lacks `.get_state`, so PWM debug can warn when `PWM_DEBUG` is enabled.

## Test/Build Signals
Build requires `CONFIG_PWM_ATMEL_HLCDC_PWM` and `MFD_ATMEL_HLCDC`. Runtime checks should cover slow-clock versus system-clock selection, errata-specific prescaler skipping, enable/disable status polling, suspend/resume reapplication, and backlight-visible duty changes.
