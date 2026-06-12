# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/link_resource.h

## Purpose
Declares link resource accessor functions used by the link service.

## Important APIs/Data Structures
- Declares `link_get_cur_res_map`, `link_restore_res_map`, and `link_get_cur_link_res`.
- Includes `link_service_types.h` for `struct dc`, `struct dc_link`, and `struct link_resource`.

## Control Flow
- No runtime control flow; implemented by `link_resource.c`.

## Dependencies
- Consumers need valid DC current state and link resource data.
- Registered through `link_factory.c` into the link service dispatch table.

## Integration Points
- Provides the public contract for snapshotting/restoring link resource maps and querying active per-link resources.

## Risks
- The map is an opaque `uint32_t *`; caller and callee must agree on bit layout macros from shared headers.
- Passing null output pointers would be unsafe; the implementation does not guard them.

## Test/Build Signals
- Compile success confirms declarations match the implementation and service table assignments.
- Functional validation should exercise resource map save/restore around HPO DP validation.
