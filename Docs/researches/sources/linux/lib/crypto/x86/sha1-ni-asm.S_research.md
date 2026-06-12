# Research: sources/linux/lib/crypto/x86/sha1-ni-asm.S

## Purpose
This file implements the SHA-1 block transform using Intel SHA extensions. It is the preferred x86 SHA-1 path when `X86_FEATURE_SHA_NI` is present.

## Important APIs/Data Structures
The exported symbol is `sha1_ni_transform(struct sha1_block_state *state, const u8 *data, size_t nblocks)`. XMM registers hold the reordered `ABCD` state, the `E` word, four rolling message vectors, saved state, and the byte-flip mask. The `do_4rounds` macro encapsulates four SHA-1 rounds plus message-schedule updates using `sha1rnds4`, `sha1nexte`, `sha1msg1`, and `sha1msg2`.

## Control Flow
The function loads and reorders the initial state, loads the big-endian byte shuffle mask, then loops over complete 64-byte blocks. For each block, it saves the old state, emits 80 rounds via repeated `do_4rounds` macro invocations, adds the saved state back, advances the input pointer, and decrements the block count. After the final block it stores the state back in the generic memory order.

## Dependencies
The file depends on `<linux/linkage.h>` and SHA-NI CPU support. It also uses SSSE3-style byte shuffle instructions. Runtime gating and kernel FPU guards are supplied by `sha1.h`; the assembly assumes it is invoked only for complete blocks and a nonzero count.

## Integration Points
`sha1.h` wraps this as `sha1_blocks_ni()` through `DEFINE_X86_SHA1_FN`, then installs it into the `sha1_blocks_x86` static call during module initialization when SHA-NI is available.

## Risks
State lane ordering is a common hazard because SHA-NI instructions expect a different layout than the generic state array. The macro conditions for `sha1msg1` and `sha1msg2` must match the SHA-1 schedule windows. Calling this without SHA-NI support would fault.

## Test/Build Signals
Build signals are clean assembly with the `sha1_ni_transform` export. Test signals include known-answer SHA-1 vectors, multi-block and single-block inputs, comparisons with generic SHA-1 under forced dispatch, and CPU-feature tests that select SHA-NI ahead of AVX/SSSE3.
