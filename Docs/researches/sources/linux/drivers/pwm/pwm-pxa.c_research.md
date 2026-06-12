# Research: sources/linux/drivers/pwm/pwm-pxa.c

## Purpose
PXA/Marvell PWM platform driver for simple MMIO PWM blocks, with optional secondary PWM channel support on platform-ID based PXA27x variants.

## Important APIs/Data Structures
- `struct pxa_pwm_chip` stores device, clock, and MMIO base.
- Platform ID table encodes whether a device has a secondary PWM using `HAS_SECONDARY_PWM`.
- Register macros cover control, duty, period, abrupt-shutdown, and full-duty bits.
- PWM op is `.apply`, with `pxa_pwm_config()` converting ns timings to prescale/PV/DC fields and selecting the secondary register window with `pwm->hwpwm ? 0x10 : 0`.

## Control Flow
Probe resolves platform ID or OF match data, allocates one or two channels, gets the clock, deasserts an optional reset, sets `of_pwm_single_xlate` for OF users, maps MMIO, and registers. Apply rejects inverted polarity, prepares/enables the clock for register access, programs either requested duty or zero duty for disabled state, then keeps the clock enabled only when transitioning to enabled. When disabling a previously enabled PWM, it drops both the temporary apply reference and the long-lived enabled reference.

## Dependencies
Depends on platform device IDs and optional OF match, common clock framework, MMIO, optional reset controller, and PWM core.

## Integration Points
Supports `pxa25x-pwm`, `pxa27x-pwm`, `pxa168-pwm`, and `pxa910-pwm` platform IDs. DT users instantiate one device per PWM channel through `marvell,pxa250-pwm`, `marvell,pxa270-pwm`, `marvell,pxa168-pwm`, or `marvell,pxa910-pwm`, all treated as a single-channel instance.

## Risks
Stopping is abrupt at the next input clock and drives output inactive. Prescale is limited to 6 bits; long periods return `-EINVAL`. Full-duty uses a special `PWMDCR_FD` bit. Clock reference accounting relies on the temporary apply enable plus retained enabled-state reference, so error and disable paths are important. Secondary channel offset must match the selected platform-ID hardware variant.

## Test/Build Signals
Build with PXA/Marvell platform support, clk/reset, OF, and PWM core. Runtime tests should cover primary vs secondary channel mapping, OF single-channel translation, full-duty special case, prescale overflow, clock reference balance, abrupt disable behavior, and platform/OF match variants.
