# Research: sources/linux/drivers/platform/x86/dual_accel_detect.h

## Purpose
This header provides shared helper logic for platform-x86 drivers to detect 2-in-1 systems that expose two accelerometers for hinge angle calculation. Such systems may report unreliable firmware tablet-mode state unless Windows-specific ACPI methods are used.

## Important APIs/data structures
`dual_accel_detect()` is the public static helper. `dual_accel_detect_bosc0200()` handles the special BOSC0200 ACPI device case by checking the I2C client count.

## Control flow
Detection returns true if ACPI has both `KIOX010A` and `KIOX020A`, a `DUAL250E` device, or a `BOSC0200` device with exactly two I2C clients. Otherwise it returns false.

## Dependencies
It depends on ACPI device lookup/presence helpers and I2C ACPI client counting. Because it is a header with static functions, each including driver gets its own copy.

## Integration points
Platform drivers can include this file to suppress broken `SW_TABLET_MODE` firmware reporting and let user space infer posture from the accelerometers.

## Risks
Detection is heuristic and based on known ACPI IDs. New hardware exposing dual accelerometers under different IDs will not be detected until the helper is extended.

## Test/build signals
Build signals are successful inclusion in C files with ACPI and I2C headers available. Runtime validation is true detection on known dual-accelerometer systems and no false positives on single-accelerometer laptops.
