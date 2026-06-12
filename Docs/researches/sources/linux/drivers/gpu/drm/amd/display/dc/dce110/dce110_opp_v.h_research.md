# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce110/dce110_opp_v.h

## Purpose
This header declares the constructor for the DCE11 underlay/video output pixel processor wrapper.

## Important APIs and Data Structures
- Declares `dce110_opp_v_construct(struct dce110_opp *opp110, struct dc_context *ctx)`.
- Includes `dc_types.h`, `opp.h`, and `core_types.h` for OPP and context type definitions.

## Control Flow
The header has no runtime control flow. It exposes the construction entry point that binds a `struct dce110_opp` to the OPP function table implemented in `dce110_opp_v.c`.

## Dependencies
- Depends on common OPP abstractions and core DC type definitions.
- The implementation depends on shared DCE OPP helper functions from `dce/dce_opp.h`.

## Integration Points
- Consumed by resource factory code that creates underlay OPP objects.
- Serves as a companion to the underlay transform and color-management headers.

## Risks
- The comment `underlay callbacks` is empty; users must know that CSC/regamma hooks are declared elsewhere.
- No ownership or destruction contract is expressed here beyond the OPP vtable's destroy callback.

## Test and Build Signals
- Compilation of consumers including this header is the main build signal.
- Runtime validation is indirect through successful OPP construction and use in DCE110 underlay pipe setup.
- No tests were run for this research pass.
