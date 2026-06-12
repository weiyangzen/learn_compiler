# Research: sources/linux/drivers/hwmon/aspeed-g6-pwm-tach.c

## Purpose
- Implements the ASPEED AST2600/AST2700 generation PWM and tachometer controller driver.
- Registers a PWM chip with 16 PWM outputs and a hwmon tachometer interface for up to 16 fan tach channels.
- Uses the newer PWM framework for output control while exposing fan RPM and tach divisors through hwmon.

## Important APIs/Data Structures
- `struct aspeed_pwm_tach_data` stores device, MMIO base, clock/reset handles, clock rate, tach presence bitmap, and current tach divisor.
- PWM register macros define per-channel control and duty-cycle fields, including clock dividers, polarity, pin enable, clock enable, period, and duty points.
- Tach register macros define per-channel control/status, enable, debounce, edge mode, clock divider, threshold, full-measurement, and raw value fields.
- `aspeed_pwm_get_state()` reconstructs period, duty, polarity, and enable state from hardware registers.
- `aspeed_pwm_apply()` computes divider settings and duty point from requested `pwm_state`, programs fixed period resolution, and updates control bits.
- `aspeed_tach_hwmon_read()` and `aspeed_tach_hwmon_write()` expose `fan*_input` and `fan*_div`.

## Control Flow
- Probe maps MMIO, enables the clock, gets/deasserts reset with devm cleanup, allocates a 16-channel PWM chip, registers it, parses child nodes for `tach-ch`, registers hwmon, and populates child platform devices.
- Child fan monitor setup reads a `tach-ch` array, marks channels present, programs debounce/edge/divider defaults, and enables tach channels.
- PWM consumers call the PWM framework, which invokes `aspeed_pwm_apply()` to program period/duty/polarity or `aspeed_pwm_get_state()` to report current state.
- Hwmon reads check channel visibility, read tach status, return zero until a full measurement is available, then convert raw tach counts to RPM using clock rate, divisor, and pulse-per-revolution assumptions.
- Hwmon writes validate fan divisors as powers of two with even log2 encodings and update the corresponding tach control field.

## Dependencies
- Depends on platform device/OF matching, devm MMIO mapping, clock and reset frameworks, PWM framework, hwmon info-channel API, bitfield helpers, and relaxed MMIO access.
- Compatible strings are `aspeed,ast2600-pwm-tach` and `aspeed,ast2700-pwm-tach`.
- Assumes a default two pulses per revolution and default tach divisor of 1024.

## Integration Points
- Integrates PWM outputs through `devm_pwmchip_add()`, making channels available to generic PWM consumers.
- Integrates fan RPM monitoring through `devm_hwmon_device_register_with_info()` with per-channel visibility based on device tree `tach-ch`.
- Calls `of_platform_populate()` after hwmon registration to allow child devices below the controller.
- Reset is asserted automatically on driver teardown through `devm_add_action_or_reset()`.

## Risks
- `priv->tach_divisor` is global even though `fan*_div` is exposed per channel, so changing one channel's divisor affects RPM conversion for all channels.
- RPM conversion divides by raw tach count; code relies on full-measurement status and nonzero hardware values to avoid invalid results.
- PWM period computation clamps dividers and uses fixed period resolution; requested periods outside hardware range return `-ERANGE` or approximate output.
- Device-tree `tach-ch` validation does not show explicit upper-bound checks in the parser path, so invalid channel numbers are a concern.

## Test/Build Signals
- Build validates PWM framework callbacks, hwmon info-channel declarations, clock/reset APIs, and AST2600 register bitfield macros.
- Runtime tests should verify PWM apply/get round trips, polarity handling, 0 percent and 100 percent duty behavior, and tach RPM updates after full measurements.
- Device-tree tests should verify only listed tach channels expose `fan*_input` and `fan*_div`.
- Thermal or fan-control consumers should validate behavior after reset/deassert and module unload cleanup.
