# Research: sources/linux/include/linux/pwm.h

## Purpose
Defines the Pulse Width Modulation consumer and provider framework API.

## Important APIs/Data Structures
Important types are `enum pwm_polarity`, `struct pwm_args`, `struct pwm_waveform`, `struct pwm_state`, `struct pwm_device`, `struct pwm_ops`, `struct pwm_chip`, `struct pwm_capture`, and `struct pwm_lookup`. APIs include state helpers, relative duty helpers, waveform operations, `pwm_apply_might_sleep()`, `pwm_apply_atomic()`, `pwm_config()`, enable/disable, chip allocation/registration, lookup-table management, and devm getters.

## Control Flow
Consumers get a PWM, initialize or read state, mutate duty/period/polarity/enabled, and apply it. Providers allocate and register a `pwm_chip` with callbacks. `IS_REACHABLE(CONFIG_PWM)` selects real APIs; disabled builds return `-EOPNOTSUPP`, `-EINVAL`, or `ERR_PTR(-ENODEV)` stubs.

## Dependencies
Uses cdev, device, err, GPIO, module, mutex, and OF infrastructure, and imports the `PWM` namespace.

## Integration Points
Backlights, LEDs, regulators, fans, SoC PWM providers, GPIO-backed PWM chips, firmware lookup, and device tree translation integrate here.

## Risks
Atomic versus might-sleep context is explicit and must be respected. State may differ from exact hardware due to rounding. Disabled PWM stubs require careful error handling by optional consumers.

## Test/Build Signals
Build with PWM enabled, module, and disabled; provider registration, apply/get-state, waveform round-trip, lookup table, OF translation, and consumer optional-path tests are relevant.
