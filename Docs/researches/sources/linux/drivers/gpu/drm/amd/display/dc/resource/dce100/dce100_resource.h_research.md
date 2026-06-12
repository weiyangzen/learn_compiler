# Research: sources/linux/drivers/gpu/drm/amd/display/dc/resource/dce100/dce100_resource.h

## Purpose
This header declares the public DCE100 resource-pool construction and validation API used by Display Core resource management.

## Important APIs/Data Structures
- Forward declarations cover `struct dc`, `struct resource_pool`, and `struct dc_validation_set`.
- `dce100_create_resource_pool()` constructs the DCE100 resource pool.
- `dce100_validate_plane()`, `dce100_validate_global()`, and `dce100_validate_bandwidth()` expose DCE100 validation hooks.
- `dce100_add_stream_to_ctx()` maps a stream into a DC state.
- `dce100_find_first_free_match_stream_enc_for_link()` selects an available stream encoder for a link.

## Control Flow
This header has declarations only. The resource factory and validation functions are implemented in `dce100_resource.c` and installed into the resource function table during pool construction.

## Dependencies
Although the header forward-declares a few structures, function signatures also rely on DC types such as `struct dc_plane_state`, `struct dc_caps`, `struct dc_state`, `struct dc_stream_state`, `struct resource_context`, `enum dc_status`, and `enum dc_validate_mode` being visible to includers.

## Integration Points
ASIC selection code includes this header to create DCE100 pools. Generic resource and validation code can call the declared functions through either direct symbols or the `resource_funcs` table populated by the implementation.

## Risks
Because several parameter types are not forward-declared in this header, include ordering matters unless upstream headers already define them. Prototype drift from the implementation would break resource-table assignment or direct calls. The unused `dc_validation_set` forward declaration suggests historical coupling.

## Test/Build Signals
Build signals include successful inclusion wherever DCE100 resource creation is selected and no prototype mismatch warnings. Runtime signals come from the implementation: resource pool creation, stream mapping, bandwidth/global/plane validation, and stream encoder selection.
