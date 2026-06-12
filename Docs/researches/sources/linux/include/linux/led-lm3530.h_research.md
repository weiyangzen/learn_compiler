# Research: sources/linux/include/linux/led-lm3530.h

## Purpose
`led-lm3530.h` provides platform data and constants for the National Semiconductor/TI LM3530 backlight LED driver.

## Important APIs/Data Structures
Constants encode full-scale current selections, ambient-light-sensor averaging times, brightness ramp times, and ALS resistor selections. `enum lm3530_mode` selects manual, ALS, or PWM operation. `enum lm3530_als_mode` selects ALS averaging, ALS1, ALS2, or ceiling input. `struct lm3530_pwm_data` carries PWM set/get callbacks. `struct lm3530_platform_data` aggregates mode, ALS configuration, current, polarity, ramp law/timing, resistor choices, ALS voltage calibration, initial brightness, and PWM callback data.

## Control Flow
There are no functions here. Board/platform code populates `struct lm3530_platform_data`; the LM3530 driver consumes it during probe to program chip registers and choose manual, ALS, or PWM control paths.

## Dependencies
The header relies on standard kernel integer and boolean types supplied by includers. It has no explicit includes, so consumers must already have type definitions such as `u8`, `u32`, and `bool`.

## Integration Points
Legacy platform-data based LM3530 users include this file when instantiating the I2C/backlight/LED device. PWM mode integrates through the callback pair rather than a generic PWM descriptor in this header.

## Risks
Numeric constants must match hardware register encodings. Calibration fields use millivolts and brightness value ranges that the driver must validate. Missing explicit type includes can expose include-order fragility.

## Test/Build Signals
Build with the LM3530 driver and any platform users. Runtime signals include probe with platform data, each operating mode, PWM callbacks, ALS calibration response, ramp behavior, and register programming checks.
