# Research: sources/linux/drivers/gpu/drm/imagination/pvr_device_info.c

## Purpose
This file maps firmware-provided feature, quirk, and enhancement bitmasks into fields of `struct pvr_device`. It validates bitmask sizes enough to warn about unsupported firmware metadata and parses feature parameters for value-bearing features.

## Important APIs/data structures
`quirks_mapping[]` and `enhancements_mapping[]` map firmware BRN/ERN bit positions to boolean offsets in `struct pvr_device`. `features_mapping[]` maps firmware feature bits to feature-present flags and optional value offsets. Public functions are `pvr_device_info_set_quirks()`, `pvr_device_info_set_enhancements()`, and `pvr_device_info_set_features()`.

## Control flow
Quirk/enhancement setters call a common helper that warns on unsupported high bits, then sets boolean fields for all mapped bits present in the firmware bitmask. Feature setting similarly warns on unsupported bits, sets feature booleans, and consumes sequential feature-parameter entries for mapped features with values, returning `-EINVAL` if the parameter stream is too short.

## Dependencies
The file depends on `pvr_device.h`, `pvr_device_info.h`, firmware device-info enum definitions, DRM logging, bit helpers, min/max helpers, and `offsetof()`.

## Integration points
Firmware validation/init code calls these setters after parsing firmware-provided device information. Query and runtime logic later use the populated fields through macros in `pvr_device.h`.

## Risks
The offset-based writes rely on mapping arrays matching firmware enum maxima, guarded by `BUILD_BUG_ON()`. Feature parameter ordering must match firmware encoding exactly.

## Test/build signals
Build-time `BUILD_BUG_ON()` catches enum/mapping size mismatches. Runtime signals include warnings for unsupported firmware bits and `-EINVAL` for malformed feature parameter streams.
