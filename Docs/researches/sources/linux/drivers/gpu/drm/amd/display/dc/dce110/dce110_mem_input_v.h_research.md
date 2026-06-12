# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce110/dce110_mem_input_v.h

## Purpose
This header declares the constructor for the DCE11 underlay/video memory-input implementation.

## Important APIs and Data Structures
- Declares `dce110_mem_input_v_construct(struct dce_mem_input *dce_mi, struct dc_context *ctx)`.
- Includes `mem_input.h` and `dce/dce_mem_input.h`, which define the base `struct mem_input`, DCE-specific wrapper, and callback table contract.

## Control Flow
The header has no runtime control flow. Its declaration lets resource construction code instantiate a `struct dce_mem_input`, then bind the underlay/video callback table implemented in `dce110_mem_input_v.c`.

## Dependencies
- Depends on shared memory-input abstractions from the AMD DC core.
- The constructor implementation depends on the caller allocating storage for `struct dce_mem_input` and passing a valid `struct dc_context`.

## Integration Points
- Used by DCE110 resource setup paths that need underlay memory input support.
- The resulting object integrates with plane programming, address flips, watermarks, and DVMM setup through the `mem_input_funcs` vtable.

## Risks
- The header exposes only construction; lifetime and allocation policy are owned externally.
- Because the constructor assigns function pointers only, callers must ensure the target object remains valid for the display pipe lifetime.

## Test and Build Signals
- A build signal is successful compilation of any DCE110 resource file including this header.
- Runtime validation comes from exercising underlay plane creation and verifying the constructed memory-input object's function table is non-null.
- No tests were run for this research pass.
