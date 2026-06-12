# Research: sources/linux/drivers/gpu/drm/amd/display/dc/resource/dce110/dce110_resource.h

## Purpose
`dce110_resource.h` declares the public DCE110 resource-pool interface and the small set of DCE110 helpers reused by neighboring resource implementations.

## Important APIs and Data Structures
- `TO_DCE110_RES_POOL(pool)` converts a generic `struct resource_pool *` back to `struct dce110_resource_pool *`.
- `struct dce110_resource_pool` embeds `struct resource_pool base`; it adds no private fields in this header.
- `dce110_resource_build_pipe_hw_param()` is a shared pipe parameter builder for DCE-style pipes.
- `dce110_create_resource_pool()` is the DCE110 pool factory.
- `dce110_find_first_free_match_stream_enc_for_link()` is a reusable stream encoder selection helper.

## Control Flow
The header itself contains no executable flow. It defines the type conversion and function declarations used by the DCE110 implementation and by later DCE revisions that reuse DCE110 pool layout or helper logic.

## Dependencies
The header includes `core_types.h` for DC core types and forward-declares `struct dc` and `struct resource_pool`. Other parameter types are expected to be visible through `core_types.h` or including translation units.

## Integration Points
- Included by `dce110_resource.c` for its own definitions.
- Included by DCE60, DCE80, DCE112, DCE120, and DCN10 resource files where the generic `resource_pool` is allocated as a `dce110_resource_pool` or where DCE110 helper routines are reused.
- The constructor declaration is consumed by ASIC-family selection code outside this file set.

## Risks
- The `container_of` macro assumes `base` remains the first embedded generic pool member in `struct dce110_resource_pool`.
- Because the pool wrapper currently has no extra fields, future private state additions must preserve all destructors that cast through `TO_DCE110_RES_POOL()`.
- The shared function declarations couple newer resource files to DCE110 behavior, so semantic changes in the C file can affect multiple ASIC generations.

## Test/Build Signals
- Compile-time signals are missing type declarations, incorrect include order, or signature drift with `dce110_resource.c`.
- Link-time signals include unresolved references from resource files that call DCE110 helpers.
