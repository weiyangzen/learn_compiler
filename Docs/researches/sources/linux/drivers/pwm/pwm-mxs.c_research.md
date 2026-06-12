# Research: sources/linux/drivers/pwm/pwm-mxs.c

## Purpose
Freescale MXS/i.MX23 PWM driver. It exposes a DT-specified number of channels backed by shared MMIO registers and one clock.

## Important APIs/Data Structures
- `struct mxs_pwm_chip` stores clock and MMIO base.
- Register macros define control, active, period, polarity, and clock divider fields.
- `cdiv_shift[]` maps hardware divider codes to shifts.
- PWM op is `.apply`.

## Control Flow
Probe reads `fsl,pwm-number`, allocates that many channels, maps MMIO, gets the clock, resets the block with `stmp_reset_block()`, sets ops, and registers. Apply ensures the clock is enabled before register access, disables the channel if requested, computes a divider and period cycles that fit 16 bits, computes duty cycles, writes ACTIVE then PERIOD in documented order, sets polarity bits, enables the channel if requested, and disables the clock for disabled states.

## Dependencies
Depends on OF compatible `fsl,imx23-pwm`, `fsl,pwm-number` property, platform MMIO, common clock, STMP reset helper, and PWM core.

## Integration Points
Consumers receive multiple channels from one PWM chip. Hardware reset at probe affects all channels in the block.

## Risks
Probe reset has a FIXME noting it should only reset if PWM is not already running, so it can disrupt bootloader-enabled outputs. On divider overflow, an early `-EINVAL` after enabling the clock may leak the clock if the channel was previously disabled. No get_state callback exists. Polarity is supported through period bits but disabled behavior depends on hardware.

## Test/Build Signals
Build with MXS/STMP support and PWM core. Runtime tests should cover DT channel count, divider overflow clock balance, register write ordering, polarity bits, and probe behavior when firmware left channels running.
