# Research: sources/linux/drivers/gpu/drm/vmwgfx/device_include/svga3d_cmd.h

## Purpose
This header defines the packed SVGA3D FIFO command ABI used by the vmwgfx driver to communicate 3D operations to VMware virtual hardware.

## Important APIs/data structures
- `SVGAFifo3dCmdId` assigns numeric IDs for legacy, guest-backed, DX, logic-op, staging, and future SVGA3D commands.
- `SVGA3dCmdHeader` is the packed command header containing command ID and byte size.
- Command payload structs cover surfaces, contexts, render state, render targets, DMA, vertex streams, shaders, queries, screen targets, MOBs, guest-backed resources, logic operations, and zero-surface operations.
- Object table structs such as `SVGAOTableMobEntry`, `SVGAOTableSurfaceEntry`, `SVGAOTableContextEntry`, `SVGAOTableShaderEntry`, and `SVGAOTableScreenTargetEntry` describe host-visible resource table entries.

## Control flow
The header has no executable flow. Runtime code writes an `SVGA3dCmdHeader` followed by the command-specific packed payload and any variable-length trailing records implied by count fields such as vertex declarations, ranges, shader constants, or rectangles.

## Dependencies
It includes `svga3d_types.h`, `svga3d_limits.h`, and `svga_reg.h`. Its definitions depend on shared integer aliases, guest pointer/MOB identifiers, surface formats, geometry types, and hardware limit macros.

## Integration points
vmwgfx command submission, validation, surface, context, shader, and screen-target code build FIFO buffers from these structs. Host parsing depends on the exact command IDs, packing, field order, and reserved-field semantics.

## Risks
This is a binary ABI: changing enum values, struct packing, field sizes, or reserved fields can break host/guest compatibility. Some command families have versioned variants (`_v2`, `_v3`, `_v4`, 64-bit MOB forms), so callers must choose variants according to negotiated capabilities.

## Test/build signals
Build coverage comes from vmwgfx objects that include `svga3d_reg.h` or this header. Runtime signals include successful command validation, host acceptance of FIFO commands, correct resource creation/destruction, and capability-specific tests for GB, DX, logic-op, and staging commands.
