# Research: sources/linux/drivers/pwm/pwm-ep93xx.c

## Purpose
This driver supports Cirrus Logic EP93xx PWM outputs. Each platform instance exposes one PWM channel with 16-bit terminal-count, duty-cycle, enable, and invert registers.

## Important APIs/Data Structures
- `struct ep93xx_pwm` stores MMIO base and `pwm_clk`.
- `ep93xx_pwm_apply()` manages polarity, clock enable, period/duty count calculation, register ordering, and enable state.
- `ep93xx_pwm_ops` provides `.apply`.

## Control Flow
Probe allocates one PWM, maps MMIO, gets the named `pwm_clk`, installs ops, and registers the chip. Apply disables before polarity changes, enables the clock to access registers, writes the invert register, then handles disabled states by clearing enable and disabling the clock. For enabled states it computes 16-bit period and duty counts, writes term and duty in an order that avoids transient invalid running values, and enables the output if it was previously disabled.

## Dependencies
The driver depends on platform devices, OF matching, MMIO accessors, the clock framework, 64-bit division helpers, and the PWM core.

## Integration Points
It binds to `cirrus,ep9301-pwm` and platform alias `ep93xx-pwm`. Different EP93xx SoCs instantiate one or two platform devices externally, each represented by a one-channel PWM chip.

## Risks
Period and duty counts must fit in 16 bits or apply returns `-EINVAL`. Polarity can only be changed while disabled. Clock enable/disable is tightly coupled to register access; imbalance would break later operations. There is no `.get_state`, limiting hardware readback and debug checks.

## Test/Build Signals
Build requires `CONFIG_PWM_EP93XX`. Runtime tests should cover 16-bit boundary values, polarity transitions, enabled versus disabled clock handling, write ordering while running, and platform instances for SoCs with one or two PWM outputs.
