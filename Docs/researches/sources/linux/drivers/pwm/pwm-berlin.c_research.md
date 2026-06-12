# Research: sources/linux/drivers/pwm/pwm-berlin.c

## Purpose
`pwm-berlin.c` drives the Marvell Berlin four-channel PWM block. It programs enable, control, duty, and terminal-count registers and handles suspend/resume register save/restore.

## Important APIs/Data Structures
- `struct berlin_pwm_chip` stores clock, MMIO base, and a per-channel suspend cache.
- `struct berlin_pwm_channel` stores enable/control/duty/tcnt register values for PM restore.
- `berlin_pwm_config()` computes period and duty counts, optionally using the real 4096 prescaler.
- `berlin_pwm_ops` provides `.apply`.

## Control Flow
Probe maps MMIO, enables the clock, installs ops, registers four PWMs, and stores the chip for PM. Apply disables before polarity changes, writes polarity, configures period/duty, and enables the channel if needed. Suspend saves all channel registers then disables the clock. Resume enables the clock and restores saved registers.

## Dependencies
The driver depends on OF matching, MMIO accessors, common clock support, PM sleep ops, and the PWM core.

## Integration Points
It binds to `marvell,berlin-pwm` and exposes four PWM channels. PM integration preserves hardware register state across system suspend.

## Risks
The comments note misleading hardware prescaler behavior; only the 4096 prescaler is useful. Requests beyond the terminal-count range return `-ERANGE`. There is no `.get_state`, so debug/readback support is limited. Polarity changes require temporary disable.

## Test/Build Signals
Build requires `CONFIG_PWM_BERLIN`. Runtime tests should cover prescaled and unprescaled period ranges, polarity transitions, PM save/restore, and all four channel register banks.
