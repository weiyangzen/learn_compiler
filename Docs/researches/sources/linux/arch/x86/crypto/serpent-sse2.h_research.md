# Research: sources/linux/arch/x86/crypto/serpent-sse2.h

## Purpose
This header abstracts the architecture-dependent SSE2 Serpent SIMD width so the glue code can call a single `xway` interface on both 32-bit and 64-bit x86.

## Important APIs and Data Structures
- `SERPENT_PARALLEL_BLOCKS` is `4` on `CONFIG_X86_32` and `8` otherwise.
- 32-bit declarations: `__serpent_enc_blk_4way`, `serpent_dec_blk_4way`.
- 64-bit declarations: `__serpent_enc_blk_8way`, `serpent_dec_blk_8way`.
- Inline wrappers:
  - `serpent_enc_blk_xway`
  - `serpent_enc_blk_xway_xor`
  - `serpent_dec_blk_xway`

## Control Flow
- There is no runtime branching; preprocessor selection chooses the width-specific symbols at build time.
- The inline wrappers normalize the calling convention and hide the boolean XOR parameter used by the encrypt worker.

## Dependencies
- Generic Serpent context definitions.
- Matching width-specific assembly implementations.
- Linux crypto type definitions.

## Integration Points
- Consumed by `serpent_sse2_glue.c`.
- Provides a stable internal interface so the same glue logic works across 32-bit and 64-bit builds.

## Risks
- Width is compile-time, not runtime; a mismatch between build assumptions and linked assembly would fail badly.
- The wrappers encode the meaning of the `xor` boolean for encrypt workers, so any signature changes must be synchronized here.

## Test/Build Signals
- Compilation and linkage on both x86_32 and x86_64 are the key build signals.
- Functional tests are indirect through `serpent_sse2_glue.c` and should confirm that the chosen `SERPENT_PARALLEL_BLOCKS` matches the actual assembly width.
