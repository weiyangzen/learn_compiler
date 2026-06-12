# Research: sources/linux/drivers/pwm/pwm-lp3943.c

## Purpose
PWM driver for the TI/National LP3943 MFD LED/PWM controller. It exposes the two LP3943 PWM generators and maps each generator to one or more open-drain output pins described by platform data or device tree.

## Important APIs/Data Structures
- `struct lp3943_pwm` stores the parent `struct lp3943`, platform data, and per-PWM `lp3943_pwm_map` copies.
- `lp3943_pwm_request_map()` claims mapped output pins with `test_and_set_bit()` in the parent `pin_used` bitmap.
- `lp3943_pwm_config()` writes `LP3943_REG_PRESCALE0/1` and `LP3943_REG_PWM0/1` after clamping period to 6250..1600000 ns.
- PWM ops are `.request`, `.free`, and `.apply`; only normal polarity is accepted.

## Control Flow
Probe gets parent LP3943 data, allocates a two-channel PWM chip, either uses parent platform data or parses `ti,pwm0`/`ti,pwm1` output arrays from DT, stores the parent pointer, sets ops, and registers. Request copies the configured output list and marks each output pin used. Apply rejects inverted polarity, disables by muxing each mapped output to `LP3943_GPIO_OUT_HIGH`, or configures prescale/duty and then muxes outputs to `LP3943_DIM_PWM0` or `LP3943_DIM_PWM1` when enabling. Free clears the claimed output bits.

## Dependencies
Depends on the LP3943 MFD core helpers (`lp3943_write_byte()`, `lp3943_update_bits()`), parent platform data or OF properties, platform child-device registration, and PWM core. It is not a standalone MMIO driver.

## Integration Points
The PWM provider is an MFD child and shares LP3943 output pins with LED/GPIO-style functions through the parent `pin_used` bitmap. OF compatible is `ti,lp3943-pwm`, and the platform alias is `lp3943-pwm`.

## Risks
LP3943 output pins are shared; request returns `-EBUSY` if any mapped output is already claimed. There is no get_state callback. Periods are silently clamped to hardware limits. Disabling drives open-drain outputs high through GPIO mode rather than a PWM disabled register.

## Test/Build Signals
Build with LP3943 MFD and PWM enabled. Runtime tests should cover DT parsing with zero and multiple outputs, output-pin conflict handling, period clamp endpoints, duty scaling, normal-polarity validation, and disable muxing to `LP3943_GPIO_OUT_HIGH`.
