# Research: sources/linux/drivers/pwm/pwm-sl28cpld.c

## Purpose
This driver controls a single PWM block inside the Kontron SL28 CPLD. The hardware is a small 32 kHz, 8-bit counter with four fixed period choices selected by a two-bit prescaler.

## Important APIs and Data Structures
`struct sl28cpld_pwm` stores the parent `regmap` and register offset. Macros convert prescaler settings to period, cycle register values to duty nanoseconds, and duty nanoseconds back to hardware cycles. The PWM callbacks are `.apply` and `.get_state`.

## Control Flow
Probe gets the parent regmap, reads the `reg` property as the CPLD offset, allocates one PWM, and registers it. `get_state()` reads control and cycle registers, decodes enable, prescaler, period, duty, and normal polarity, then clamps invalid bootloader-created duty values to the period. Apply rejects inverted polarity, chooses the closest supported period not greater than the request, calculates the cycle count, applies the 100% duty workaround for prescaler 0, and writes duty/control in an order intended to avoid invalid intermediate values.

## Dependencies
The driver depends on a parent MFD/regmap provider, platform properties, bitfield helpers, and the PWM core. It does not manage clocks because the clock is fixed in the CPLD.

## Integration Points
The OF compatible is `kontron,sl28cpld-pwm`. The platform `reg` property selects the PWM block offset relative to the parent regmap.

## Risks
Prescaler and duty writes are not atomic; write failures can leave mixed settings. Switching prescaler can glitch because the counter is not reset. The hardware cannot generate 100% duty at prescaler 0, so the driver changes the prescaler for that all-on case.

## Test and Build Signals
Build requires regmap and PWM support. Runtime checks should include all four supported periods, 100% duty workaround behavior, invalid boot state clamping in `.get_state()`, and failure handling for parent regmap access.
