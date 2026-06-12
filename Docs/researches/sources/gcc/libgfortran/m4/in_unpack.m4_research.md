# Research: sources/gcc/libgfortran/m4/in_unpack.m4

## Purpose
- Generates the inverse helper for `in_pack.m4`, scattering contiguous temporary storage back into a descriptor-shaped destination array.

## Important APIs/Data Structures
- Uses descriptor extent/stride accessors from `libgfortran.h` plus `index_type` traversal arrays.
- Emits a kind-specialized routine named from `iparm.m4` metadata so each supported storage kind gets its own unpack helper.
- Includes `string.h`, although the core loop is elementwise pointer movement rather than bulk `memcpy`.

## Control Flow
- Rejects null or empty destinations early.
- Detects contiguous destinations and returns immediately without copying when the packed buffer already aliases the dense destination layout.
- Otherwise traverses the destination in element order and writes values out from the contiguous source buffer.

## Dependencies
- Depends on descriptor helpers from `libgfortran.h` and type naming from `iparm.m4`.
- Emission is guarded by `HAVE_<rtype>` so unsupported kinds are skipped.

## Integration Points
- Used after temporary packed-kernel execution to restore results into potentially strided libgfortran descriptors.
- Participates in the same generated-source workflow as `in_pack.m4`.

## Risks
- A mistaken contiguous fast path would silently skip required writes.
- Scatter logic assumes descriptor extents and strides are internally consistent; malformed descriptors would corrupt memory.
- The helper does not own the packed buffer, so caller lifetime mistakes remain possible.

## Test/Build Signals
- Empty-array and contiguous-array short circuits are clear behavioral branches that libgfortran regression tests can probe.
- Build relies on the same per-kind feature macros and GNU m4 regeneration pipeline as the corresponding pack helper.
