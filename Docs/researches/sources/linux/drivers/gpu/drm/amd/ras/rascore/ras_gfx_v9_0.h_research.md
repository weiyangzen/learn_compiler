# Research: sources/linux/drivers/gpu/drm/amd/ras/rascore/ras_gfx_v9_0.h

## Purpose
`ras_gfx_v9_0.h` declares the driver-facing GFX v9 RAS subblock enumeration and the v9 ops table exported to the generic GFX adapter.

## Important APIs/Data Structures
`enum ras_gfx_v9_subblock` enumerates CPC, CPF, CPG, GDS, SPI, SQ, SQC, TA, TCA, TCC, TCI, TCP, TD, EA, and UTC subblocks. It includes grouped start/end markers for ranges. The header exports `gfx_ras_func_v9_0`.

## Control Flow
There is no direct flow. The enum values are used as indexes into `ras_gfx_v9_0_subblocks[]` in `ras_gfx_v9_0.c`, and the exported ops table is selected by `ras_gfx.c`.

## Dependencies
The header is standalone except for the expected visibility of `struct ras_gfx_ip_func` through included code.

## Integration Points
GFX TA error injection passes `sub_block_index` values that must match this enum. The version selector maps supported GFX IP versions to the exported v9 ops table.

## Risks
The enum ordering is ABI-like inside the driver because it indexes a parallel table. Adding, removing, or reordering values without updating `ras_gfx_v9_0_subblocks[]` can validate the wrong subblock or produce unsupported errors.

## Test/Build Signals
Build should verify the exported symbol declaration matches the definition. Tests should include table-size and populated-entry checks across the enum range, especially around range boundaries.
