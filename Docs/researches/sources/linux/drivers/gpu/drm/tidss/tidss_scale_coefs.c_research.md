# Research: sources/linux/drivers/gpu/drm/tidss/tidss_scale_coefs.c

## Purpose
Provides fixed FIR scaling coefficient tables for TIDSS/DISPC scaler programming and a selector that maps a calculated FIR increment to a coefficient set.

## Important APIs/Data Structures
Static `tidss_scale_coefs` tables cover 5-tap and 3-tap coefficient variants for named scaling ranges from M32 down to M8 plus special upscaling choices. Public API is `tidss_get_scale_coefs`.

## Control Flow
`tidss_get_scale_coefs` converts `firinc` to an integer `inc` representing the scale factor class, scans the coefficient range table, and returns either the 5-tap or 3-tap table. If no range matches, it logs an error and returns `NULL`.

## Dependencies
Uses Linux device logging and kernel helpers. It exports data through `tidss_scale_coefs.h` and is consumed by DISPC scaling setup.

## Integration Points
`tidss_dispc.c` calls this selector while calculating plane scaling for RGB and YUV luma/chroma paths before writing scaler coefficients.

## Risks
Coefficient selection directly affects image quality and scaler correctness. A `NULL` return is only logged by the selector; callers must avoid programming invalid coefficients. Tables are hand/static data derived from another driver, so transcription errors are difficult to detect by build tests.

## Test/Build Signals
Build checks table types. Runtime signals are absence of "Coefficients not found" logs and visually correct scaled output across upscaling/downscaling cases.
