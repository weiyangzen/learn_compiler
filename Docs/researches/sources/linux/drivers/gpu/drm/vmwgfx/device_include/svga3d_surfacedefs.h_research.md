# Research: sources/linux/drivers/gpu/drm/vmwgfx/device_include/svga3d_surfacedefs.h

## Purpose
This header defines static metadata for SVGA3D surface formats: channel roles, block dimensions, bytes per block, pitch granularity, bit depths, and bit offsets.

## Important APIs/data structures
- `SVGA3dBlockDesc` is a bitmask taxonomy for color, depth, stencil, compressed, typeless, signed, unsigned, normalized, sRGB, YUV, planar, bump, and BC formats.
- `SVGA3dChannelDef` describes per-channel bit sizes or semantic aliases.
- `SVGA3dSurfaceDesc` combines a `SVGA3dSurfaceFormat` with block metadata and channel layout.
- `g_SVGA3dSurfaceDescs[]` is the static descriptor table indexed in the same order as surface formats.
- `STATIC_CONST` adapts the table declaration for Windows versus normal C builds.

## Control flow
There is no executable flow. Consumers look up a `SVGA3dSurfaceDesc` by format value and use block dimensions, bytes-per-block, and channel metadata to compute pitches, sizes, or validate format usage.

## Dependencies
The header includes `svga3d_types.h` for `SVGA3dSurfaceFormat`, `SVGA3dSize`, and integer aliases. It is wrapped for C++ consumers with `extern "C"`.

## Integration points
vmwgfx surface allocation, format validation, and copy/update paths use this metadata to reason about resource sizes and format capabilities alongside devcap flags.

## Risks
The table must stay synchronized with `SVGA3dSurfaceFormat` enum values. Because it is static const in normal builds, each including translation unit may get a private copy. Any malformed table entry or duplicated format row can produce wrong pitch/size math.

## Test/build signals
Build signals include successful compilation of all table initializers against the format enum. Runtime signals include correct pitch and size calculations for RGB, depth/stencil, compressed BC, YUV planar, typeless, and high-bit-depth formats.
