# Research: sources/linux/drivers/pwm/pwm-lpc18xx-sct.c

## Purpose
NXP LPC18xx State Configurable Timer PWM driver. It uses SCT events and match registers to provide up to 16 outputs, with one event reserved for the global period.

## Important APIs/Data Structures
- `struct lpc18xx_pwm_chip` stores MMIO base, clock/rate, period bounds, global period event, event bitmap, and per-channel duty event assignments.
- `struct lpc18xx_pwm_data` records each channel's allocated duty event.
- PWM ops are `.request`, `.free`, and `.apply`.

## Control Flow
Probe maps MMIO, enables the `pwm` clock, validates rate, computes period bounds, configures SCT unified 32-bit counter mode, reserves event 0 for period reset, sets event control/limit registers, starts the timer, then registers the chip. Request allocates a free event for channel duty. Apply disables/re-enables if active polarity changes, validates shared period constraints, writes period and duty match/matchrel registers, and programs output set/clear and conflict resolution events. Remove unregisters and halts the SCT counter.

## Dependencies
Depends on OF compatible `nxp,lpc1850-sct-pwm`, platform MMIO, clock framework, bitmap event allocation, and PWM core.

## Integration Points
Consumers request PWM channels, but each active channel consumes one SCT event. The global period event means all active outputs must share period unless only one channel is requested.

## Risks
Only 15 simultaneous PWM channels are possible because one event is reserved. Shared period changes return `-EBUSY` once multiple duty events are allocated. Clock rates above 1 GHz are rejected to avoid arithmetic overflow. Polarity changes while enabled momentarily disable the output.

## Test/Build Signals
Build with LPC18xx platform clock and PWM support. Runtime tests should cover event exhaustion, shared-period conflicts, min/max period range, polarity changes while active, and remove halting the counter.
