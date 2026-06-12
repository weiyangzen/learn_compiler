# Research: sources/linux/drivers/pwm/pwm-rockchip.c

## Purpose
This driver supports several Rockchip PWM register layouts as one-channel PWM chips. It abstracts register offsets, prescaler, polarity support, lock support, and enable bit patterns through per-compatible match data.

## Important APIs and Data Structures
`struct rockchip_pwm_chip` stores PWM and APB clocks, MMIO base, and `struct rockchip_pwm_data`. `struct rockchip_pwm_regs` describes duty, period, counter, and control offsets. `struct rockchip_pwm_data` captures the hardware variant: prescaler, polarity, lock capability, and enable mask.

## Control Flow
Probe maps registers, gets the PWM clock and optional APB clock, prepares and enables them long enough to detect whether the hardware is already running, assigns match data, registers the PWM chip, and leaves the PWM clock enabled only if the channel was already enabled. Apply enables clocks, reads current state, disables the output before polarity changes on variants without lock support, writes period/duty/polarity via `rockchip_pwm_config()`, toggles enable if needed, and then releases clocks.

## Dependencies
The driver depends on platform MMIO resources, clock APIs, OF match data, device properties, 64-bit math, and the PWM core. It does not use runtime PM; clock lifetime is managed directly.

## Integration Points
Supported compatibles include `rockchip,rk2928-pwm`, `rockchip,rk3288-pwm`, `rockchip,vop-pwm`, and `rockchip,rk3328-pwm`. The PWM core calls `.get_state()` and `.apply()`, while the variant table bridges old and new register layouts.

## Risks
On hardware without lock support, polarity changes while enabled require a stop/start transition that can glitch. `get_state()` enables both clocks but if enabling the second clock fails after enabling the first, the first is not disabled on that error path. Period and duty are capped to 32-bit ticks, which silently rounds very large requests down to the maximum representable tick count.

## Test and Build Signals
Build should cover all match-data variants. Runtime validation should check initial enabled detection, polarity behavior on lock and non-lock variants, and clock refcount balance when applying enabled and disabled states.
