# Research: sources/linux/include/trace/events/pwm.h

## Purpose
Defines the `pwm` trace system for PWM waveform conversion, read/write, apply, and get operations.

## Important APIs/Data Structures
`pwm_round_waveform_tohw`, `pwm_round_waveform_fromhw`, `pwm_read_waveform`, `pwm_write_waveform`, and the `pwm` event class for `pwm_apply` and `pwm_get`. Important structures are `struct pwm_device`, `struct pwm_waveform`, and `struct pwm_state`-like period/duty/polarity data.

## Control Flow
PWM core/drivers emit conversion events around hardware/software waveform rounding, read/write events around hardware access, and apply/get events for state transitions. Trace fields capture device label/chip, period, duty, offset, polarity, and error/status values.

## Dependencies
Includes `linux/pwm.h` and `linux/tracepoint.h`.

## Integration Points
These probes support debugging PWM consumers and drivers by showing requested, rounded, written, read, applied, and retrieved waveform state.

## Risks
Waveform rounding traces can be misread unless hardware resolution constraints are known. Device names expose board topology. Frequent PWM updates can create high trace volume.

## Test/Build Signals
Build validates PWM type visibility. Runtime signals are apply/get and read/write traces when a PWM consumer changes period or duty cycle.
