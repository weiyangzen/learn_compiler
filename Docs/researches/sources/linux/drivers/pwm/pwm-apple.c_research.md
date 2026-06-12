# Research: sources/linux/drivers/pwm/pwm-apple.c

## Purpose
This driver supports the Apple SoC fixed PWM controller used by Asahi-supported systems. It exposes one PWM channel backed by on/off cycle registers and a control register.

## Important APIs/Data Structures
- `struct apple_pwm` stores the MMIO base and cached clock rate.
- `apple_pwm_apply()` writes on/off cycle counts and control bits.
- `apple_pwm_get_state()` reads control and cycle registers to reconstruct enabled, period, and duty.
- `apple_pwm_ops` provides `.apply` and `.get_state`.

## Control Flow
Probe maps the MMIO resource, gets and enables the clock, rejects clock rates above one GHz to avoid arithmetic overflow, installs ops, and registers one PWM. Apply rejects inverted polarity. Enabled states convert duty and period to cycle counts, clamp each to 32 bits, write `ON_CYCLES` and `OFF_CYCLES`, then enable output/update. Disabled states write zero to control.

## Dependencies
The driver depends on OF platform matching, MMIO accessors, clock framework support, and the generic PWM core.

## Integration Points
It binds to `apple,s5l-fpwm` and provides a one-channel PWM chip for device-tree consumers. The clock framework supplies the reference rate used by all timing conversions.

## Risks
Only normal polarity is supported. Register writes are shadowed until the control register update, so write ordering matters. Very large requested periods or duties are clamped to 32-bit cycle counts. A zero control register drives constant low, which is the disable behavior.

## Test/Build Signals
Build requires `CONFIG_PWM_APPLE`. Runtime signals include successful clock acquisition, valid MMIO mapping, correct disable-to-low behavior, and `get_state()` matching the programmed cycle counts. Boundary tests should cover near-maximum 32-bit cycle values.
