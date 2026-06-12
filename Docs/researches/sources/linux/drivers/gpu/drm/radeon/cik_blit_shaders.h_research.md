# Research: sources/linux/drivers/gpu/drm/radeon/cik_blit_shaders.h

## Purpose

`cik_blit_shaders.h` provides a precomputed CIK graphics-state packet table for Radeon blit operations. It gives the driver a known 3D-engine baseline for blits without dynamically generating every context register write at runtime.

## Important APIs/Data Structures

- `static const u32 cik_default_state[]` is the central table. It contains packetized register writes for depth/stencil state, clip rectangles, viewport scissors, color masks, blend/depth control, primitive/rasterization defaults, streamout defaults, centroid priorities, anti-aliasing defaults, and vertex reuse controls.
- `static const u32 cik_default_size = ARRAY_SIZE(cik_default_state);` exposes the number of dwords in the state table.
- Packet header words such as `0xc0066900`, `0xc0046900`, and `0xc0226900` encode groups of sequential register writes, with comments naming the hardware registers targeted by following values.

## Control Flow

There is no C control flow. A blit path includes the header, copies or emits `cik_default_state` into a command stream, and uses `cik_default_size` as the dword count. The table establishes neutral state for depth, stencil, clipping, viewport, blending, primitive setup, and related render controls before the operation-specific blit state is emitted elsewhere.

## Dependencies

The header assumes the including translation unit has already defined `u32` and `ARRAY_SIZE`. It has no explicit includes and is protected by `CIK_BLIT_SHADERS_H`. The data depends conceptually on the CIK PM4/context-register packet format, but the file stores literal packet words rather than using symbolic packet-building macros.

## Integration Points

The main integration point is the Radeon CIK blit implementation, which can reuse this state block as a baseline for GPU-assisted buffer/image movement. The table is intended to be consumed by command-submission code that already understands PM4 packet emission and can append dynamic registers such as resource addresses, formats, dimensions, shader program addresses, and draw commands.

## Risks

The table is opaque hardware data: a wrong packet count, register offset, or value can cause GPU faults, corrupt render state, or produce incorrect blits. The C compiler cannot validate that encoded packet lengths match following dwords. Because the objects are `static const` in a header, every including translation unit gets its own internal copy. Consumers must not treat the table as a complete command stream; it is only the default state portion.

## Test/Build Signals

Build validation requires `u32` and `ARRAY_SIZE` to be in scope. Runtime validation is indirect through successful CIK blits without command processor faults, GPU hangs, or visible data corruption. Debugging signals include failures that appear only in the CIK blit path while surrounding ring, fence, and memory-management paths remain healthy.
