# Research: sources/linux/drivers/gpu/drm/loongson/lsdc_gfxpll.h

## Purpose
Declares Loongson shared GFX PLL parameter, operation, object, and creation API types.

## Important APIs/Data Structures
Defines `struct loongson_gfxpll_parms`, `struct loongson_gfxpll_funcs`, and `struct loongson_gfxpll`. Exposes `loongson_gfxpll_create()`.

## Control Flow
No executable control flow is present.

## Dependencies
Depends on DRM device types and standard integer types through included headers.

## Integration Points
Used by central driver state, device creation, and debugfs clock reporting.

## Risks
The operations table allows update even though the current implementation is a stub. Callers must check the returned pointer from creation before using funcs.

## Test/Build Signals
Compile-time signal is shared PLL type use across driver and debugfs. Runtime signal is a non-null `ldev->gfxpll` after device creation.
