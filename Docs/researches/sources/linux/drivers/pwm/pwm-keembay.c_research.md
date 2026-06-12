# Research: sources/linux/drivers/pwm/pwm-keembay.c

## Purpose
Intel Keem Bay PWM platform driver exposing six channels with per-channel high/low count and lead-in registers.

## Important APIs/Data Structures
- `struct keembay_pwm` stores device, clock, and MMIO base.
- Register macros define six channels, 16-bit high/low counts, enable bit, and lead-in fields.
- PWM ops are `.apply` and `.get_state`.

## Control Flow
Probe allocates a six-channel chip, gets and enables the clock with devm cleanup, maps registers, sets ops, and registers. get_state reads enable and high/low counters, converts counts to nanoseconds using the clock rate, and reports normal polarity. Apply rejects inverted polarity, clears lead-in/repeat fields to infinite repeat with no lead-in, reads current state, disables immediately if requested, otherwise converts duty and remaining low time to 16-bit counts, writes the high/low register, and enables if transitioning from disabled.

## Dependencies
Depends on OF compatible `intel,keembay-pwm`, platform MMIO, common clock framework, and PWM core.

## Integration Points
Registers as `pwm-keembay`; consumers see independent channels sharing a single clock but independent high/low registers.

## Risks
Only normal polarity is supported. Count conversion can return `-ERANGE` for long periods or duty/low portions exceeding 16 bits. Disabling does not complete the current period. Reconfiguration completes the current period according to the driver comment, but the code writes registers directly and relies on hardware behavior.

## Test/Build Signals
Build with Keem Bay platform support and PWM core. Runtime tests should cover boundary counts, normal-polarity enforcement, get_state conversion, enable/disable transitions, and clock-rate assumptions.
