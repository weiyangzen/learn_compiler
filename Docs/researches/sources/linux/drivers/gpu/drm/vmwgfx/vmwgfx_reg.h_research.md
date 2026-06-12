# Research: sources/linux/drivers/gpu/drm/vmwgfx/vmwgfx_reg.h

## Purpose
Provides kernel-space virtual hardware definitions that supplement the imported SVGA3D register headers. It defines small command/descriptor structures and sync reason constants used by vmwgfx.

## Important APIs/data structures
Defines `struct svga_guest_mem_descriptor`, `struct svga_fifo_cmd_fence`, `SVGA_SYNC_GENERIC`, and `SVGA_SYNC_FIFOFULL`, then includes `device_include/svga3d_reg.h` for the larger SVGA register set.

## Control flow
This is a declaration-only header. Including code uses the structures and constants when building FIFO commands, guest-memory descriptors, and synchronization flows.

## Dependencies
Depends on `linux/types.h` for fixed-width integer types and on the local SVGA3D device register header.

## Integration points
Included by broader vmwgfx driver headers and implementation files that need SVGA virtual hardware command definitions.

## Risks
The definitions mirror a virtual hardware ABI, so layout changes would break command compatibility. The header also couples local kernel-only structures with the large imported device include set.

## Test/build signals
Compile coverage is the primary signal. Runtime validation comes indirectly from successful FIFO command submission, fences, and guest-memory operations.
