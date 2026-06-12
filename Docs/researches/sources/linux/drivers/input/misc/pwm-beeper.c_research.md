# Research: sources/linux/drivers/input/misc/pwm-beeper.c

## Purpose
Generic PWM-backed beeper driver. It exposes `SND_BELL` and `SND_TONE` through an input device and drives a PWM plus amplifier regulator.

## Important APIs/Data Structures
`struct pwm_beeper` tracks the input device, PWM, `amp` regulator, work item, current period, default bell frequency, suspend state, and regulator state. It uses `pwm_apply_might_sleep()`, `pwm_set_relative_duty_cycle()`, `regulator_enable()/disable()`, and input sound capabilities.

## Control Flow
Probe obtains the PWM, initializes it disabled, obtains the amplifier regulator, reads optional `beeper-hz`, creates the input device, and registers `pwm_beeper_event()` and close callbacks. Input sound events convert frequency to nanosecond period and schedule work unless suspended. The worker enables the PWM at 50% duty cycle and powers the amplifier, or disables both. Suspend marks the device suspended under the input event lock, cancels work, and stops output; resume clears suspension and schedules work to restore any nonzero period.

## Dependencies
Depends on platform/OF instantiation, PWM provider, regulator named `amp`, workqueues, and input sound event support.

## Integration Points
Userspace writes sound events through evdev or kernel callers. Device tree can set `compatible = "pwm-beeper"` and `beeper-hz`.

## Risks
Very high requested frequencies can produce tiny periods; no range validation is done beyond rejecting negative values. Regulator enable failure after PWM enable must disable PWM, which the code handles. Suspend uses event-lock ordering to avoid resubmitted work.

## Test/Build Signals
Build signal is successful compile with PWM/regulator/input. Runtime checks are `SND_BELL` default tone, `SND_TONE` frequency changes, zero-value silence, amplifier regulator state transitions, and suspend/resume silence/restoration.
