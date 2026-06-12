# Research: sources/linux/include/linux/mfd/lp8788-isink.h

## Purpose
This header defines LP8788 current-sink register addresses and masks used by LED/current-sink child code.

## Important APIs/Data Structures
Register macros cover current-sink control, ISINK1/2 output current, ISINK3 output current, and PWM registers for ISINK1-3. Masks select the packed current fields for ISINK1, ISINK2, and ISINK3. `LP8788_ISINK_MAX_PWM` defines the 6-bit PWM limit, and `LP8788_ISINK_SCALE_OFFSET` defines the current-scaling offset used by consumers.

## Control Flow
Consumers enable/configure current sinks, write packed output-current fields, and set per-channel PWM values within the supported range.

## Dependencies
The header is macro-only and depends on LP8788 parent/regmap code elsewhere for register access.

## Integration Points
LP8788 LED or current-sink drivers include this file while using the LP8788 MFD parent to perform register I/O. The packed current masks ensure all current-sink users agree on field placement.

## Risks
ISINK1 and ISINK2 share one output-current register, so updates must preserve the sibling field. PWM values above `LP8788_ISINK_MAX_PWM` must be clamped or rejected. Current scaling must match hardware expectations to avoid overdriving LEDs.

## Test/Build Signals
Build signal is compilation of LP8788 current-sink/LED consumers. Runtime signals include current level changes on each sink, independent ISINK1/2 updates without field corruption, PWM dimming across the 0-63 range, and no regmap write errors.
