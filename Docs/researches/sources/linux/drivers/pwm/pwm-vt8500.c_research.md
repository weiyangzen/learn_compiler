# Research: sources/linux/drivers/pwm/pwm-vt8500.c

## Purpose
This file implements the Linux PWM provider driver for VIA/WonderMedia VT8500-class PWM hardware. It registers a two-channel `pwm_chip` for the `via,vt8500-pwm` devicetree compatible, maps the controller MMIO register block, acquires the input clock, and translates generic PWM state changes into prescaler, period, duty, polarity, and enable register writes.

## Important APIs and Data Structures
- `struct vt8500_chip` stores the MMIO base and controller clock retrieved at probe time.
- `VT8500_NR_PWMS` exposes two implemented PWM channels even though the SoC register layout reserves room for four.
- Register helpers `REG_CTRL()`, `REG_SCALAR()`, `REG_PERIOD()`, `REG_DUTY()`, and `REG_STATUS` define the per-channel stride and update-status register.
- Control bits include `CTRL_ENABLE`, `CTRL_INVERT`, `CTRL_AUTOLOAD`, `CTRL_LOAD_PRESCALE`, and `CTRL_LOAD_PERIOD`.
- `vt8500_pwm_ops` exposes only `.apply`, so all configuration, polarity, and enable/disable sequencing is driven through the modern PWM apply path.
- Probe uses `devm_pwmchip_alloc()`, `devm_clk_get_prepared()`, `devm_platform_ioremap_resource()`, and `devm_pwmchip_add()`.

## Control Flow
`vt8500_pwm_probe()` validates that an OF node exists, allocates a PWM chip with embedded private data, assigns operations, gets a prepared clock, maps MMIO, and registers the chip. Runtime state changes enter `vt8500_pwm_apply()`. If polarity changes while the channel is running, the driver disables the channel before writing the inversion bit. Disabled target states only disable already-running hardware. Enabled target states always call `vt8500_pwm_config()` to program period and duty, then call `vt8500_pwm_enable()` if the channel was not previously enabled.

`vt8500_pwm_config()` enables the clock temporarily, converts requested nanoseconds into clock cycles, chooses a 10-bit prescaler and 12-bit period value, computes duty cycles from the scaled period value, writes scalar, period, and duty registers, and sets autoload. Each write is followed by `vt8500_pwm_busy_wait()`, which polls the hardware update-status bit for up to an approximate 10 ms loop budget. `vt8500_pwm_enable()` leaves the clock enabled while the PWM runs; `vt8500_pwm_disable()` clears `CTRL_ENABLE`, waits for the update, and disables the clock.

## Dependencies
The driver depends on the Linux PWM, platform-device, devicetree match, MMIO, clock, and module frameworks. It uses kernel division helpers from `asm/div64.h`, `loops_per_jiffy` for the busy wait budget, and `readl()`/`writel()` for register access. The device tree must provide a compatible node, a memory resource, and a clock source.

## Integration Points
The driver integrates with the PWM core as a provider named `vt8500-pwm`. Consumers use normal PWM APIs and device-tree PWM references. The OF match table binds `via,vt8500-pwm`. Power and clock behavior is tied directly to enable state: configuration briefly enables the clock, while active output keeps the clock enabled until disable.

## Risks
- The status wait loop is a CPU busy wait and uses an approximate loop calculation rather than a timeout helper.
- `vt8500_pwm_config()` cannot represent periods requiring prescale values above 1023 and returns `-EINVAL`.
- The duty calculation uses `pv * duty_ns / period_ns`; with the period register programmed as `pv`, exact edge cases may differ from ideal PWM framework rounding.
- Polarity changes require a disable/re-enable sequence, so callers may observe a gap when changing polarity on a running channel.
- There is no `.get_state`, so initial hardware state is not reported back through the PWM core.

## Test and Build Signals
Build coverage comes from compiling the platform driver with PWM and OF support enabled for an architecture that includes this source. Useful runtime signals are successful probe logs, `dev_err_probe()` failures for missing clocks/MMIO, PWM sysfs or consumer-driven period/duty changes, and absence of `Waiting for status bits ... timed out` warnings. Hardware tests should cover minimum periods, prescaler overflow rejection, polarity switching while enabled, and clock reference behavior across enable/disable.
