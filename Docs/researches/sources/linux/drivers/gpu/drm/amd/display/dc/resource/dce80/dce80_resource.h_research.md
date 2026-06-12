# Research: sources/linux/drivers/gpu/drm/amd/display/dc/resource/dce80/dce80_resource.h

## Purpose
`dce80_resource.h` declares resource-pool constructors for DCE8-family display hardware.

## Important APIs and Data Structures
- `dce80_create_resource_pool(num_virtual_links, dc)` creates DCE8.0 resources.
- `dce81_create_resource_pool(num_virtual_links, dc)` creates DCE8.1 resources.
- `dce83_create_resource_pool(num_virtual_links, dc)` creates DCE8.3 resources.
- No private DCE80 structure is exposed; all constructors return generic `struct resource_pool *`.

## Control Flow
The header is declaration-only. Runtime behavior is selected by whichever constructor the ASIC dispatch code calls.

## Dependencies
It includes `core_types.h` and forward-declares `struct dc` and `struct resource_pool`.

## Integration Points
- Included by `dce80_resource.c`.
- Consumed by DC initialization/ASIC selection code for DCE8 variants.
- Keeps variant-specific construction hidden behind the shared resource-pool abstraction.

## Risks
- The three constructors share the same signature, so correct variant dispatch is a caller responsibility.
- Header and implementation signature drift would break DCE8 initialization at compile or link time.

## Test/Build Signals
- Compile/link tests verify all constructor symbols exist and match declarations.
- Runtime coverage should include at least one initialization path for each exposed variant.
