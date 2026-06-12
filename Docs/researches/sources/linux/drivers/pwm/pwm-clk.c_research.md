# Research: sources/linux/drivers/pwm/pwm-clk.c

## Purpose
`pwm-clk.c` adapts a clock that supports rate and duty-cycle control into a one-channel PWM provider.

## Important APIs/Data Structures
- `struct pwm_clk_chip` stores the underlying `struct clk` and whether this driver enabled it.
- `pwm_clk_apply()` maps PWM period to clock rate and duty cycle to `clk_set_duty_cycle()`.
- `pwm_clk_ops` provides `.apply`.

## Control Flow
Probe allocates one PWM, gets a prepared clock, registers the chip, and stores it for removal. Apply disables by calling `clk_disable()` only if the PWM was previously enabled. Enabling calls `clk_enable()`, sets rate to `ceil(1s / period)`, adjusts duty for inverted polarity, and calls `clk_set_duty_cycle()`.

## Dependencies
The driver depends on OF platform matching, the common clock framework including duty-cycle support, and the PWM core.

## Integration Points
It binds to `clk-pwm` and lets PWM consumers use clock outputs through the PWM API. It integrates with clock providers rather than direct PWM hardware.

## Risks
The clock API cannot provide reliable `.get_state()` here. Enabling the clock before setting rate and duty creates a window with previous settings. Period and duty changes are separate clock calls, so updates are not atomic. Underlying clock limitations define actual 0%/100% behavior.

## Test/Build Signals
Build requires `CONFIG_PWM_CLK`. Runtime tests should use a clock provider that implements `clk_set_rate()` and `clk_set_duty_cycle()`, and should cover enable/disable balancing, inverted polarity conversion, removal while enabled, and error propagation from clock operations.
