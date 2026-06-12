# Research: sources/linux/drivers/gpu/drm/xe/xe_guc_hwconfig.h

## Purpose
Declares the GuC hwconfig table management and query helpers.

## Important APIs/Data Structures
- `xe_guc_hwconfig_init()`
- `xe_guc_hwconfig_size()`
- `xe_guc_hwconfig_copy()`
- `xe_guc_hwconfig_dump()`
- `xe_guc_hwconfig_lookup_u32()`

## Control Flow
No executable control flow is present. The API implies initialization before copy, dump, or lookup, with `size()` allowing callers to detect unavailable tables.

## Dependencies
Includes Linux integer types and forward declares `struct drm_printer` and `struct xe_guc`.

## Integration Points
Used by GuC initialization, userspace query support, diagnostics, and any code needing a single firmware hwconfig attribute.

## Risks
Callers of `copy()` must provide a buffer large enough for `xe_guc_hwconfig_size()`. The API does not encode that buffer size, so correctness relies on caller discipline.

## Test/Build Signals
Compile-time users validate prototypes. Runtime tests should cover unsupported platforms returning size zero, supported platforms returning nonzero data, and lookup success/failure cases.
