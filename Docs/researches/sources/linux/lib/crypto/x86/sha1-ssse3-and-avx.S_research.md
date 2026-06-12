# Research: sources/linux/lib/crypto/x86/sha1-ssse3-and-avx.S

## Purpose
This source contains the SSSE3 and AVX SHA-1 block transforms that serve as fallback SIMD paths below AVX2 and SHA-NI. The two variants share the same round structure while swapping message-schedule macros and move instructions.

## Important APIs/Data Structures
The exported symbols are `sha1_transform_ssse3(struct sha1_block_state *state, const u8 *data, size_t nblocks)` and `sha1_transform_avx(struct sha1_block_state *state, const u8 *data, size_t nblocks)`. The state is five 32-bit words. A 64-byte stack circular buffer holds precomputed `W + K` words. XMM registers hold message schedule windows, byte-swap masks, and constants; GPRs hold SHA-1 working variables.

## Control Flow
`SHA1_VECTOR_ASM` emits each function prologue, sets up a stack work area, computes the end pointer from `nblocks`, and invokes `SHA1_PIPELINED_MAIN_BODY`. The main body precomputes the first schedule window, performs 80 rounds per block using the `RR` macro family, updates the hash state, and loops until the input pointer reaches the end. The file first instantiates the SSSE3 version with legacy SSE instructions, then redefines schedule macros to AVX forms and instantiates the AVX version.

## Dependencies
The file depends on `<linux/linkage.h>`, SSSE3 for `pshufb`/`palignr`, and AVX for the AVX instantiation. Runtime CPU feature selection and FPU ownership are handled in `sha1.h`. The transform assumes complete 64-byte blocks and does not implement final padding.

## Integration Points
`sha1.h` declares and wraps both transforms through `DEFINE_X86_SHA1_FN`. Dispatch chooses SHA-NI first, then AVX2 for sufficiently capable CPUs, then AVX, then SSSE3. The AVX2 wrapper also calls `sha1_transform_avx` for short inputs below its optimal threshold.

## Risks
This file uses macro redefinition to generate two functions, so changes to shared macros can affect both variants differently after `.purgem` sections. The cleanup zeroes stack workspace, and removing it could leak intermediate schedule material. The dummy-source logic near the end of input must continue to avoid out-of-bounds reads during late schedule precomputation.

## Test/Build Signals
Build signals include both transform symbols being present. Test signals include forced SSSE3 and AVX dispatch runs, SHA-1 known-answer vectors, block-count boundary tests, and comparison to the generic implementation for randomized inputs and chunking.
