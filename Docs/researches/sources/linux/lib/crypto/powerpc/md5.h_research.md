# Research: sources/linux/lib/crypto/powerpc/md5.h

## Purpose

`md5.h` is the PowerPC architecture hook for MD5 block compression. It exposes the assembly transform and wires it into the generic MD5 block API.

## Important APIs and Data Structures

- `ppc_md5_transform(u32 *state, const u8 *data, size_t nblocks)` is the assembly entry point.
- `md5_blocks(struct md5_block_state *state, const u8 *data, size_t nblocks)` is the architecture override used by the generic MD5 implementation.
- `struct md5_block_state` supplies the `h` array that maps directly to the assembly state pointer.

## Control Flow

`md5_blocks()` is a minimal wrapper: it passes `state->h`, the input pointer, and the complete block count to `ppc_md5_transform()`. Padding, buffering, and final digest emission remain outside this header in the generic MD5 library.

## Dependencies

The header depends on generic MD5 type definitions and the assembly object from `md5-asm.S`. It assumes callers only pass complete 64-byte MD5 blocks.

## Integration Points

This file is included by the library MD5 implementation when building for PowerPC. It replaces the default block compressor while preserving the generic public MD5 API.

## Risks

The wrapper has no runtime feature gate; the assembly must be valid for the configured PowerPC target. Type/layout compatibility between `state->h` and `u32 *state` is required. Passing partial blocks would be a caller bug and would make the assembly read beyond the intended input.

## Test and Build Signals

Build signals include successful linkage to `ppc_md5_transform`. Runtime signals include MD5 self-tests and randomized digest comparisons against the generic implementation for messages spanning many block counts.
