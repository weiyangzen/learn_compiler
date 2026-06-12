# Research: sources/linux/include/linux/platform_data/gpio-htc-egpio.h

## Purpose
This header describes HTC external GPIO expander platform data, including register ranges, GPIO directions, initial output values, and IRQ acknowledgement behavior.

## Important APIs/data structures
- `HTC_EGPIO_OUTPUT` and `HTC_EGPIO_INPUT` are convenience direction masks for all-output or all-input chip descriptors.
- `struct htc_egpio_chip` describes one GPIO chip/register range with register start, GPIO base, GPIO count, direction bitfield, and initial values.
- `struct htc_egpio_platform_data` gives bus/register widths, IRQ base/count, ack polarity behavior, ack register location, and an array/count of chip descriptors.

## Control flow
Platform setup splits the expander into chip descriptors. The driver uses register and bus width to access hardware, creates GPIO chips for each range, initializes directions/outputs, and sets up IRQ handling using the ack settings.

## Dependencies
The header is self-contained for platform data and uses standard integer/unsigned-long types from the surrounding kernel context.

## Integration points
HTC board files, GPIO subsystem registration, and IRQ handling integrate through these descriptors.

## Risks
`num_gpios` is limited by `BITS_PER_LONG` for direction/initial-value masks. Register width and bus width must match hardware alignment. `invert_acks` and `ack_register` mistakes can leave interrupts stuck or unacknowledged.

## Test/build signals
Build signals include GPIO expander driver compilation with the pdata. Runtime checks should cover GPIO direction/value setup, IRQ allocation from `irq_base`, and correct interrupt acknowledgement polarity.
