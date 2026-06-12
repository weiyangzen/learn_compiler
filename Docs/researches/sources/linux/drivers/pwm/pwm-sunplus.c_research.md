# Research: sources/linux/drivers/pwm/pwm-sunplus.c

## Purpose
This driver supports the Sunplus SP7021 PWM block with four channels. It converts requested PWM period and duty into per-channel frequency and duty registers and only supports normal polarity.

## Important APIs and Data Structures
`struct sunplus_pwm` stores MMIO base and the PWM clock. Register macros define shared mode registers, per-channel `FREQ` and `DUTY`, enable/counter bits, bypass bits for full-high output, and frequency/duty field limits.

## Control Flow
Probe maps registers, gets and enables the clock for the device lifetime, registers a managed cleanup action to disable the clock, and registers four PWM channels. Apply rejects polarity changes relative to current state, disables by clearing output and counter bits, or computes `dd_freq`, writes frequency, computes duty or bypass for 100% duty, then writes duty, mode1 counter enable, and mode0 output enable. `get_state()` reports enabled state from mode0, reconstructs period and duty from FREQ/DUTY, and reports normal polarity.

## Dependencies
The driver depends on platform MMIO, a clock provider, managed cleanup actions, bitfield helpers, 64-bit math, and the PWM core.

## Integration Points
The OF compatible is `sunplus,sp7021-pwm`. The clock is enabled once at probe and kept running, so consumers do not drive runtime clock state.

## Risks
Parameter changes are not period-synchronized; writing FREQ before DUTY creates a short window with new frequency and old duty as documented. The driver only rejects polarity changes rather than explicitly rejecting all non-normal requested polarity, so behavior depends on cached PWM core polarity. Disable drives output low.

## Test and Build Signals
Runtime tests should verify normal-only polarity, disabled low output, 100% duty bypass, maximum frequency saturation, and `.get_state()` reconstruction. Build requires clock and PWM core support.
