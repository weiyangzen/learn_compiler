# Research: sources/linux/drivers/gpu/drm/xe/xe_step.h

## Purpose
Declares stepping discovery and formatting helpers.

## Important APIs/Data Structures
The header exposes platform, pre-GMDID, GMDID, and name conversion functions, plus `xe_step_to_gmdid()` for converting symbolic steps back to GMD_ID spacing.

## Control Flow
Device discovery calls one of the get functions depending on platform capability, then consumers use stored step values or names for workarounds and diagnostics.

## Dependencies
Depends on Linux types and `xe_step_types.h`.

## Integration Points
Included by platform detection, device info, workaround, and test code.

## Risks
`xe_step_to_gmdid()` assumes normal GMD_ID spacing and should not be used for symbolic values below `STEP_A0` or special future/forever values.

## Test/Build Signals
Compile coverage checks declarations against implementation. Runtime output through `xe_step_name()` should match expected stepping names.
