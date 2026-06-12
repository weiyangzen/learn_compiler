# Research: sources/linux/include/linux/hwmon-vid.h

## Purpose
This header declares voltage identification conversion helpers used by hardware monitoring drivers that expose or consume CPU VRM/VRD VID codes.

## Important APIs/Data Structures
`vid_from_reg(int val, u8 vrm)` converts a VID register code to millivolts. `vid_which_vrm()` detects the applicable VRM version. `vid_to_reg(int val, u8 vrm)` is an inline inverse conversion for supported VRM 9.0 and 9.1 encodings, returning a VID code or `-EINVAL`/`-1` for unsupported VRM or out-of-range voltage.

## Control Flow
Drivers determine a VRM version, then convert between register VID codes and millivolt values. The inline `vid_to_reg()` switches on the VRM version and only accepts 1100-1850 mV for VRM 9.x.

## Dependencies
The header uses kernel integer types and error constants. Implementations for `vid_from_reg()` and `vid_which_vrm()` are external to this file.

## Integration Points
It integrates with legacy hwmon/lm_sensors style voltage reporting and drivers whose chips store voltage limits as VID codes rather than direct millivolt values.

## Risks
Only VRM 9.0/9.1 are supported by `vid_to_reg()`, so using it for newer encodings gives `-EINVAL`. Rounding in the integer formula must match hardware expectations. Callers must handle negative return values before writing a register.

## Test/Build Signals
Build drivers that call these helpers. Runtime tests should verify known VRM 9.x conversions, boundary voltages, unsupported VRM versions, and userspace hwmon voltage attributes.
