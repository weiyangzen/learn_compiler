# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dcn20/display_mode_vba_20v2.h

## Purpose

This header exposes the public DCN 2.0v2 VBA calculation entry points implemented by `display_mode_vba_20v2.c`. It is intentionally narrow: consumers only get functions for recalculation and full mode support/system configuration, while the large collection of helper formulas remains private to the C file.

## Important APIs and Data Structures

- `void dml20v2_recalculate(struct display_mode_lib *mode_lib);` recalculates the selected DCN20v2 mode outputs in place through the shared `display_mode_lib` object.
- `void dml20v2_ModeSupportAndSystemConfigurationFull(struct display_mode_lib *mode_lib);` runs the full mode support and system configuration validation path.
- The only type named in the API is `struct display_mode_lib`. The header does not include the defining header directly, so users must include or otherwise see the struct declaration through surrounding DML headers before using these prototypes.

The include guard is `_DCN20V2_DISPLAY_MODE_VBA_H_`.

## Control Flow

The header has no runtime control flow. Its role is compile-time linkage: it declares two functions that other DCN/DML code can call. Internally, `dml20v2_recalculate()` is the broader orchestration function, while `dml20v2_ModeSupportAndSystemConfigurationFull()` is the lower-level full validation/configuration routine.

## Dependencies

The header depends on `struct display_mode_lib` being declared by another included header in the translation unit. It does not include `display_mode_lib.h` itself. This keeps the header minimal but creates an ordering dependency for consumers.

The implementation file includes this header after `../display_mode_lib.h`, satisfying that dependency locally.

## Integration Points

This file is the public bridge from the DCN20v2-specific VBA implementation to the rest of the display mode library. Any code selecting the DCN20v2 model can use these prototypes to invoke the relevant mode support and recalculation paths.

The header also constrains the intended surface of `display_mode_vba_20v2.c`: helper functions such as prefetch, VM row byte, DSC delay, and pipe configuration calculators are not exported here and should be treated as implementation details.

## Risks

- Because `struct display_mode_lib` is not declared in the header, direct inclusion in a new translation unit without prior DML type declarations can fail to compile or trigger inconsistent prototype visibility.
- The exported functions mutate a large shared structure in place. The header gives no constness or ownership hints, so callers must know the initialization and sequencing contract from surrounding DML code.
- Adding more prototypes here would broaden the supported API surface and make hardware-derived helper formulas harder to change safely.

## Test and Build Signals

The build signal for this header is straightforward: translation units that include it must already have a visible declaration of `struct display_mode_lib`, and the linker must find the two implementations in `display_mode_vba_20v2.c`.

There are no runtime diagnostics in the header. Functional validation comes from callers successfully invoking these APIs and observing the expected `mode_lib->vba` mode support, selected state, and recalculated timing/bandwidth outputs.
