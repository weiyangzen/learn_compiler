# Research: sources/linux/drivers/pwm/pwm-lpc32xx.c

## Purpose
NXP LPC32xx single-channel PWM driver. It programs a compact register containing enable, pin level, period divisor, and duty fields.

## Important APIs/Data Structures
- `struct lpc32xx_pwm_chip` stores the clock and MMIO base.
- Register bits include `PWM_ENABLE` and `PWM_PIN_LEVEL`; lower fields encode divisor and duty.
- PWM op is `.apply`, with helper functions for config, enable, and disable.

## Control Flow
Probe allocates one PWM, maps MMIO, gets the clock, clears `PWM_PIN_LEVEL` so disabled output has the default level, sets ops, and registers. Apply rejects inverted polarity, disables if requested, otherwise computes period divisor and duty field, writes lower 16 register bits, and enables the clock/control bit on transition from disabled to enabled.

## Dependencies
Depends on OF compatible `nxp,lpc3220-pwm`, platform MMIO, common clock framework, and PWM core.

## Integration Points
Registers as `lpc32xx-pwm` for consumers such as backlights or simple board outputs.

## Risks
Only normal polarity is supported. Period divisor is limited to the represented range and returns `-ERANGE` outside it. Duty computation uses inverted hardware semantics (`period_ns - duty_ns`). No get_state callback is provided.

## Test/Build Signals
Build with LPC32xx platform and PWM core. Runtime tests should validate divisor bounds, 0% and 100% duty handling, normal-polarity rejection path, and clock enable/disable balance.
