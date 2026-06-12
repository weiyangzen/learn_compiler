# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce110/dce110_opp_v.c

## Purpose
This file constructs the DCE11 underlay/video OPP wrapper and binds it to the shared DCE OPP operations for dynamic expansion, format programming, bit-depth reduction, and destruction.

## Important APIs and Data Structures
- Exports `dce110_opp_v_construct(struct dce110_opp *opp110, struct dc_context *ctx)`.
- Defines a static `struct opp_funcs funcs` table with entries from the common `dce_opp` implementation.
- Uses `struct dce110_opp`, whose `base` embeds the generic `struct output_pixel_processor`.

## Control Flow
Construction assigns `opp110->base.funcs` to the local function table and stores the DC context. There is no additional register programming in this file; all behavior is delegated through function pointers to shared OPP helpers.

## Dependencies
- `dce/dce_opp.h` provides the shared OPP helper functions.
- DCE11 register headers are included for this implementation family, though this file itself only wires callbacks.
- `dm_services.h` and DCE context types supply allocation and context dependencies indirectly.

## Integration Points
- Used by DCE110 resource construction to create an OPP for the underlay/video path.
- Complements `dce110_opp_csc_v.c` and `dce110_opp_regamma_v.c`, whose color functions are exposed through the transform callback table rather than this OPP function table.

## Risks
- The local function table does not include CSC or regamma callbacks; those must be reached through the transform path.
- Constructor does not validate `opp110` or `ctx`, so caller-side allocation and initialization must be correct.

## Test and Build Signals
- Build signal is successful compilation and linking with `dce/dce_opp.o`.
- Runtime signal is a constructed underlay OPP whose generic format and bit-depth callbacks work during pipe programming.
- No tests were run for this research pass.
