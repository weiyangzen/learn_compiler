# Research: sources/linux/lib/crypto/sm3.c

## Purpose
This file implements the SM3 cryptographic hash library, including generic block compression and streaming APIs, with optional architecture acceleration.

## Important APIs/Data Structures
Exports include `sm3_init()`, `sm3_update()`, `sm3_final()`, and one-shot `sm3()`. Important objects are `struct sm3_ctx`, `struct sm3_block_state`, the SM3 IV, and the pre-rotated constant table `K[64]`.

## Control Flow
`sm3_block_generic()` executes the 64 SM3 rounds using macros for boolean functions, permutations, and the rolling 16-word message schedule. Update accumulates bytecount, fills a partial block if present, compresses full blocks through `sm3_blocks`, and buffers any tail. Finalization appends SM3 padding and big-endian bit length, compresses the last block, emits big-endian state words, and zeroizes the context.

## Dependencies
It depends on `<crypto/sm3.h>`, kernel export/module helpers, unaligned big-endian access, rotations, and optional `$(SRCARCH)/sm3.h` when `CONFIG_CRYPTO_LIB_SM3_ARCH` is set.

## Integration Points
The public API is used by kernel crypto library consumers needing SM3. Architecture hooks can replace only `sm3_blocks`, preserving shared streaming logic.

## Risks
The unrolled macro-heavy compressor is sensitive to argument ordering and rolling schedule indexes. SM3 uses XOR feed-forward rather than SHA-2-style addition, so generic hash assumptions must not be applied carelessly.

## Test/Build Signals
SM3 KUnit vectors and architecture fast-path/fallback comparisons validate behavior. Module init calls `sm3_mod_init_arch()` only when an architecture hook defines it.
