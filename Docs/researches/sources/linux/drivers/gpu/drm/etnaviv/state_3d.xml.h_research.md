# Research: sources/linux/drivers/gpu/drm/etnaviv/state_3d.xml.h

## Purpose
`state_3d.xml.h` is a cut-down generated register header for 3D, shader, compute, texture, and cache-related Etnaviv state. It supplies named constants used when programming 3D pipeline state.

## Important APIs/Data Structures
The file defines macros for CL configuration/workgroup registers, pixel shader registers, shader uniform ranges, vertex shader output/cache controls, texture cache flush, and NTE descriptor flush bits. Examples include `VIVS_CL_CONFIG`, `VIVS_PS_INPUT_COUNT`, `VIVS_SH_HALTI5_UNIFORMS(i0)`, `VIVS_VS_ICACHE_CONTROL`, and `VIVS_TS_FLUSH_CACHE`.

## Control Flow
There is no executable control flow. Consumers expand the macros while constructing command streams or validating/programming GPU state.

## Dependencies
It is derived from the broader rules-ng-ng register XML set but intentionally cut down for this kernel subset. It uses the same macro style as the other Etnaviv state headers.

## Integration Points
The header integrates with Etnaviv command validation and command-buffer construction paths that need 3D/compute state register names. It complements `state.xml.h` and `state_hi.xml.h`.

## Risks
The file contains repeated definitions for `VIVS_CL_CONFIG_DIMENSIONS` mask/shift/helper in the researched subset, which may be harmless if identical but is still a generated-header quality signal. Missing registers in a cut-down header can also block consumers that expect the full generated set.

## Test/Build Signals
Compile-time signals are the main coverage: all consumers needing 3D state macros must build without missing or conflicting definitions. Runtime signals are indirect through successful 3D command streams and shader/cache configuration.
