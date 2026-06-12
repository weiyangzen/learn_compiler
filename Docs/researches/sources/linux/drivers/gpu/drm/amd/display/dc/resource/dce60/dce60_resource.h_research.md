# Research: sources/linux/drivers/gpu/drm/amd/display/dc/resource/dce60/dce60_resource.h

## Purpose
`dce60_resource.h` declares the resource-pool constructors for three DCE6-family hardware variants.

## Important APIs and Data Structures
- `dce60_create_resource_pool(num_virtual_links, dc)` creates a DCE6.0 resource pool.
- `dce61_create_resource_pool(num_virtual_links, dc)` creates a DCE6.1 resource pool.
- `dce64_create_resource_pool(num_virtual_links, dc)` creates a DCE6.4 resource pool.
- The header exposes only generic `struct resource_pool *` results and no private pool data.

## Control Flow
The header has no runtime flow. It provides constructor declarations for the ASIC selection layer to call after identifying the exact DCE6 sub-generation.

## Dependencies
The header includes `core_types.h` and forward-declares `struct dc` and `struct resource_pool`.

## Integration Points
- Included by `dce60_resource.c`.
- Used by higher-level display-core initialization for DCE6 variants.
- The constructors hide sub-generation differences behind the generic resource-pool interface.

## Risks
- Callers must select the correct constructor; the type system does not distinguish DCE60, DCE61, and DCE64 beyond function name.
- Signature drift between header and implementation would break all DCE6 resource creation.

## Test/Build Signals
- Compile and link coverage verify all three constructor declarations match definitions.
- Runtime coverage requires exercising each sub-generation path on matching ASIC IDs or targeted initialization tests.
