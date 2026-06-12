# Research: sources/linux/lib/crypto/sparc/sha1_asm.S

## Purpose
This file implements the SPARC64 SHA-1 block transform using hardware SHA opcodes.

## Important APIs/Data Structures
It exposes `sha1_sparc64_transform`, which takes `%o0` as the digest/state pointer, `%o1` as input data, and `%o2` as the block count.  Floating-point registers hold the five SHA-1 state words and input schedule words.

## Control Flow
The routine enters VIS half context, loads state words, checks whether the data pointer is 8-byte aligned, and selects an aligned or unaligned load path.  Each loop loads one 64-byte block, invokes the `SHA1` opcode macro sequence, decrements the block count, and advances the input pointer.  The unaligned path uses `alignaddr` and `faligndata` to assemble aligned register data before the same transform.

## Dependencies
It depends on Linux linkage, SPARC opcode macros, and VIS assembly entry/exit helpers.  `sparc/sha1.h` performs CPU feature gating before this routine is called.

## Integration Points
The routine is called through `sha1_blocks()` from the generic SHA-1 update/final/HMAC paths.  It mutates the generic `struct sha1_block_state` in place.

## Risks
The alignment path and register assignment are the highest-risk areas.  The block count must be nonzero when called, matching the generic compressor convention.  VIS context entry/exit must be balanced to preserve kernel FPU state.

## Test/Build Signals
SPARC64 assembly builds validate syntax and symbol export.  SHA-1 KUnit vectors over aligned and unaligned buffers validate both load paths.
