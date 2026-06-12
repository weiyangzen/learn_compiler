# Research: sources/linux/drivers/pwm/pwm-ab8500.c

## Purpose
`pwm-ab8500.c` drives one AB8500 PMIC PWM output per platform device. It converts Linux PWM state into AB8500 MISC bank PWM output control registers.

## Important APIs/Data Structures
- `struct ab8500_pwm_chip` stores the hardware PWM ID derived from `pdev->id - 1`.
- `ab8500_pwm_apply()` programs duty and frequency fields and toggles the enable bit.
- `ab8500_pwm_get_state()` reconstructs enable, period, and duty from AB8500 registers.
- `ab8500_pwm_ops` provides `.apply` and `.get_state`.

## Control Flow
Probe validates platform IDs 1 through 31, allocates a one-channel chip, stores `hwid`, installs ops, and registers the chip. Apply rejects inverted polarity. Enabled states compute a divider from requested period against the 9.6 MHz source, compute duty steps, write low and high duty/frequency bytes, and then enable the selected output bit. Disabled states clear the output enable bit in `AB8500_PWM_OUT_CTRL7_REG`.

## Dependencies
The driver depends on AB8500 MFD register access through `abx500_*_register_interruptible()`, platform devices from the AB8500 core, and the generic PWM framework.

## Integration Points
It integrates as a platform driver named `ab8500-pwm` and as a PWM provider with one PWM per child platform device. Register access is through the parent device supplied by the AB8500 MFD layer.

## Risks
Only normal polarity is supported. The hardware has fixed 1024-step periods and a narrow frequency table, so some requested periods return `-EINVAL` or are rounded by calculation. The code relies on platform IDs to map registers; invalid IDs are rejected. Register operations are interruptible and can fail at every access.

## Test/Build Signals
Build requires `CONFIG_PWM_AB8500` with AB8500 core support. Runtime signals include successful platform probe, valid register writes to `AB8500_PWM_OUT_CTRL1/2/7`, correct disable behavior, and `get_state()` matching programmed period/duty within the driver's rounding model.
