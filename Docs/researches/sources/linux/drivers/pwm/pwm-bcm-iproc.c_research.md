# Research: sources/linux/drivers/pwm/pwm-bcm-iproc.c

## Purpose
This driver supports Broadcom iProc PWM controllers with four channels, per-channel prescalers, period counters, duty counters, enable bits, and polarity bits.

## Important APIs/Data Structures
- `struct iproc_pwmc` stores MMIO base and clock.
- `iproc_pwmc_apply()` computes prescale, period, and duty counts from requested nanoseconds.
- `iproc_pwmc_get_state()` reads enable, polarity, prescale, period, and duty back from hardware.
- `iproc_pwm_ops` provides `.apply` and `.get_state`.

## Control Flow
Probe allocates four PWMs, maps MMIO, enables the clock, initializes all channels to full-drive and normal polarity, and registers the chip. Apply iterates prescaler values until period and duty fit 16-bit limits, disables the channel, writes prescale/period/duty/polarity, and re-enables if requested. Enable and disable include required 400 ns delays.

## Dependencies
The driver depends on OF platform matching, MMIO accessors, the common clock framework, nanosecond delay support, and the PWM core.

## Integration Points
It binds to `brcm,iproc-pwm` and exposes four PWM channels. State readback supports PWM core initialization and debug checks.

## Risks
Requested periods below the minimum count or beyond the maximum prescaler/counter range return `-EINVAL`. Changing configuration always disables the channel first, which can glitch output. The clock rate must be nonzero for meaningful state reconstruction.

## Test/Build Signals
Build requires `CONFIG_PWM_BCM_IPROC`. Runtime tests should cover prescaler selection boundaries, polarity transitions, 400 ns enable sequencing, `get_state()` reconstruction, and all four channel register offsets.
