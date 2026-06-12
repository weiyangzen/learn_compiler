# Research: sources/linux/drivers/gpu/drm/amd/display/dc/resource/dce120/dce120_resource.h

## Purpose
`dce120_resource.h` is the public declaration point for the DCE12 resource-pool constructor.

## Important APIs and Data Structures
- `dce120_create_resource_pool(num_virtual_links, dc)` returns a generic `struct resource_pool *` for DCE12 hardware.
- The header forward-declares `struct dc` and `struct resource_pool`; it defines no private DCE120 pool wrapper.

## Control Flow
There is no executable control flow in the header. Its constructor declaration is called by DC initialization code that has identified DCE12 hardware.

## Dependencies
The header includes `core_types.h` for shared DC type definitions and uses `uint8_t`, `struct dc`, and `struct resource_pool`.

## Integration Points
- Included by `dce120_resource.c`.
- Used by higher-level ASIC dispatch code to instantiate DCE12 resources.
- Keeps DCE120 construction hidden behind the generic resource pool interface.

## Risks
- Any signature change must be coordinated with callers and the C implementation.
- Since only a generic pointer is exposed, all DCE120-specific behavior must be accessible through `resource_pool->funcs` or other shared DC structures.

## Test/Build Signals
- Compile-time coverage checks type availability and matching function prototypes.
- Link-time coverage verifies `dce120_create_resource_pool()` is defined when DCE120 support is enabled.
