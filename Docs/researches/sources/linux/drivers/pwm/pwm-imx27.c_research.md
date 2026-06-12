# Research: sources/linux/drivers/pwm/pwm-imx27.c

## Purpose
i.MX27 and later i.MX PWM driver for a single-channel enhanced PWM block. It supports period/duty programming, polarity, state readback, FIFO handling, and an erratum workaround for sample register updates.

## Important APIs/Data Structures
- `struct pwm_imx27_chip` stores bulk clocks, MMIO base, and cached duty cycle for disabled-state readback.
- Register definitions cover PWMCR/PWMSR/PWMSAR/PWMPR/PWMCNR fields.
- Core helpers include `pwm_imx27_get_state()`, `pwm_imx27_sw_reset()`, `pwm_imx27_wait_fifo_slot()`, and `pwm_imx27_apply()`.
- PWM ops are `.apply` and `.get_state`.

## Control Flow
Probe allocates one channel, gets `ipg` and `per` clocks, maps MMIO, and registers. get_state enables clocks, reads enable, polarity, prescaler, period, and either PWMSAR or cached duty, then disables clocks. Apply computes prescale, period cycles, and duty cycles; if enabling from disabled it enables clocks and resets the block, otherwise it waits for FIFO space. It applies the ERR051198 workaround by conditionally writing the old SAR before the new one with interrupts disabled, then writes period/control fields and caches duty. Disabling clears the enable bit and clocks.

## Dependencies
Depends on platform MMIO, bulk clock APIs, local IRQ control for the erratum window, OF compatible `fsl,imx27-pwm`, and PWM core.

## Integration Points
Platform driver name is `pwm-imx27`. Consumers receive readback support, including cached duty when hardware cannot read PWMSAR while disabled.

## Risks
Disabling drives output to 0 regardless of configured polarity. The erratum workaround is timing-sensitive and cannot fully solve very short periods. FIFO waits can sleep for one period. Prescale/period math must avoid register limits, and cached duty may differ from hardware if external firmware modifies registers.

## Test/Build Signals
Build with i.MX clocks and PWM core. Runtime tests should cover get_state disabled/enabled, polarity transitions, high-frequency limits, FIFO-full behavior, ERR051198 decreasing-duty scenario, and clock balancing on failed apply.
