# Research: sources/linux/drivers/pwm/pwm-samsung.c

## Purpose
This driver supports Samsung SoC PWM/timer blocks, including older S3C and Exynos variants. It exposes PWM output channels while coordinating with the Samsung clocksource timer driver for shared register access.

## Important APIs and Data Structures
`struct samsung_pwm_chip` stores variant data, inverter and disabled masks, MMIO base, base and optional external clocks, and per-channel cached timing. `struct samsung_pwm_channel` caches period, duty, and tick duration. The variant data comes from `struct samsung_pwm_variant` in `clocksource/samsung_pwm.h`.

## Control Flow
Probe parses OF or platform variant data, maps registers, gets the timers clock, initializes output inversion for available PWM outputs, optionally gets `pwm-tclk0` and `pwm-tclk1`, and registers the chip. Apply disables before polarity changes, rejects periods over one second, computes timer input rate and divisors, writes TCNTB/TCMPB, triggers manual update where needed, and enables autoreload/start if the channel was previously off.

## Dependencies
The driver depends on MMIO, clocks, OF/platform data, PWM core, and the `samsung_pwm_lock` shared with the clocksource driver when both are built. It uses spinlocks around shared TCFG/TCON updates and simple PM resume handling.

## Integration Points
OF compatibles include `samsung,s3c2410-pwm`, `samsung,s3c6400-pwm`, `samsung,s5p6440-pwm`, `samsung,s5pc100-pwm`, and `samsung,exynos4210-pwm`. The `samsung,pwm-outputs` property determines which timer channels may be requested as PWM outputs.

## Risks
Hardware polarity naming is inverted relative to the PWM API, so `pwm_samsung_set_polarity()` intentionally maps normal polarity to the hardware invert bit. A true 0% duty is not available and is coerced to one tick. The driver has no `.get_state()`, so resume relies on cached channel state for requested PWMs.

## Test and Build Signals
Validation should cover OF parsing of `samsung,pwm-outputs`, resume restoration, 100% duty disable handling, and coexistence with `CONFIG_CLKSRC_SAMSUNG_PWM`. Build signals include successful inclusion of `clocksource/samsung_pwm.h`.
