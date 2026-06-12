# Research: sources/linux/drivers/gpu/drm/vc4/vc4_packet.h

## Purpose
Defines the VC4 V3D command-list packet ABI used by the binning/render command-list generator and validator. It names packet opcodes, fixed packet sizes, tile-buffer modes, render/binning configuration bits, shader-state flags, primitive formats, and texture descriptor fields.

## Important APIs/Data Structures
- `enum vc4_packet`: hardware packet opcodes plus the driver-private `VC4_PACKET_GEM_HANDLES` relocation packet.
- `VC4_PACKET_*_SIZE`: byte sizes consumed by validators and RCL sizing.
- `VC4_TILING_FORMAT_*`, `VC4_LOADSTORE_*`, `VC4_RENDER_CONFIG_*`, and `VC4_BIN_CONFIG_*`: bitfield constants for surface load/store, render target, and binner setup packets.
- `enum vc4_texture_data_type` and `VC4_TEX_P*_*`: texture descriptor type and field masks used during uniform/texture relocation.

## Control Flow
This header has no runtime control flow. Its constants drive packet parsing in `vc4_validate.c`, render command-list emission in `vc4_render_cl.c`, and texture/surface bounds decisions shared by validation and render setup.

## Dependencies
- Includes `vc4_regs.h` for `VC4_MASK`, `VC4_GET_FIELD`, and `VC4_SET_FIELD`.
- Uses Linux bit macros such as `BIT()` through the included register header.

## Integration Points
- `vc4_validate_bin_cl()` indexes packet sizes and opcodes to whitelist user binning CL packets.
- `vc4_get_rcl()` and helpers emit packet bytes based on these opcodes and sizes.
- Texture validation in `reloc_tex()` decodes `VC4_TEX_P0/P1/P2` fields to determine formats, dimensions, mipmaps, cube-map stride, and buffer bounds.

## Risks
- Packet sizes and bitfield definitions must exactly match hardware encoding; any drift corrupts command-list parsing or GPU execution.
- `VC4_PACKET_GEM_HANDLES` is not a real hardware packet, so it must stay filtered out before the validated CL reaches V3D.
- The header contains duplicated definitions for the full-resolution load/store low bits, which is harmless for identical macro bodies but a maintenance signal.

## Test/Build Signals
- Build coverage comes from all VC4 files that include the header, especially validator and render CL code.
- Runtime validation signals include rejected packet sizes/opcodes and `DRM_DEBUG` messages from packet-specific validators.
