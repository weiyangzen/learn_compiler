# Research: sources/linux/lib/crypto/x86/sha256-ssse3-asm.S

## Purpose
This source implements the SSSE3 SHA-256 block transform for x86_64. It is the baseline SIMD fallback used when newer SHA-NI, AVX2, or AVX paths are unavailable but SSSE3 exists.

## Important APIs/Data Structures
The exported symbol is `sha256_transform_ssse3(struct sha256_block_state *state, const u8 *data, size_t nblocks)`. GPRs carry the eight SHA-256 working words. XMM registers hold four message-schedule vectors, the active `W + K` vector, byte-swap mask, and shuffle constants. The stack frame stores the input end pointer, current input pointer, and one transfer vector.

## Control Flow
The function saves registers, aligns the stack, computes the input end pointer, and loads the current hash state. Each block is loaded as four XMM vectors and byte-swapped from big-endian order. Three scheduling loops compute rounds 0-47 while extending the message schedule, and a final loop handles rounds 48-63. The updated working words are added back into the state, then the input pointer advances to the next 64-byte block.

## Dependencies
The file depends on `<linux/linkage.h>` and SSSE3 instructions such as `pshufb` and `palignr`. Runtime selection and FPU context management are handled by the C wrapper in `sha256.h`.

## Integration Points
`sha256.h` declares this transform through `DEFINE_X86_SHA256_FN(sha256_blocks_ssse3, sha256_transform_ssse3)` and selects it after SHA-NI, Zhaoxin PHE, AVX2, and AVX checks fail. It shares the same state layout and complete-block contract as the generic SHA-256 path.

## Risks
This code is older and macro-heavy, so small edits can disturb instruction scheduling or register alias assumptions. It uses unaligned input loads but still requires complete blocks. As a SIMD transform, it must only run with safe kernel FPU access.

## Test/Build Signals
Build signals are successful assembly and symbol linkage. Test signals include forced SSSE3 dispatch, SHA-256 known-answer vectors, multi-block randomized comparisons to generic SHA-256, and fallback tests when `irq_fpu_usable()` is false.
