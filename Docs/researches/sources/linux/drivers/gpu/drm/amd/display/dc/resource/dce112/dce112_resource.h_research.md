# Research: sources/linux/drivers/gpu/drm/amd/display/dc/resource/dce112/dce112_resource.h

## Purpose
`dce112_resource.h` declares the DCE11.2 resource constructor and selected validation/stream-mapping helpers that are used outside the DCE112 C file.

## Important APIs and Data Structures
- `dce112_create_resource_pool(num_virtual_links, dc)` creates a DCE112 resource pool.
- `dce112_validate_with_context(...)` is declared as a context-aware validation API, though the listed C file does not define it.
- `dce112_validate_bandwidth(dc, context, validate_mode)` exposes DCE bandwidth validation.
- `dce112_add_stream_to_ctx(dc, new_ctx, dc_stream)` exposes DCE112 stream resource mapping.

## Control Flow
The header has declaration-only flow. Consumers call the constructor during DC initialization and may bind the exported validation or stream-add functions into other resource callback tables.

## Dependencies
The header includes `core_types.h` and forward-declares `struct dc` and `struct resource_pool`. The function signatures rely on DC core types such as `dc_state`, `dc_stream_state`, `dc_validation_set`, and `dc_validate_mode`.

## Integration Points
- Included by `dce112_resource.c`.
- Included by DCE120 and DCN10 resource code for helper reuse.
- Constructor is intended for ASIC-family resource selection outside this subset.

## Risks
- `dce112_validate_with_context()` is only declared in this file subset; if no definition exists elsewhere in the build, it would create link failures for callers.
- Signature drift between declarations and implementations will break both direct users and resource callback assignments.
- Exporting `dce112_add_stream_to_ctx()` makes clock-mapping behavior shared across ASIC generations.

## Test/Build Signals
- Compile-time coverage verifies type visibility from `core_types.h`.
- Link-time coverage verifies that every declared symbol used by other objects has a matching definition.
