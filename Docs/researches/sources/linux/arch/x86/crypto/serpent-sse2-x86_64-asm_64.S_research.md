# Research: sources/linux/arch/x86/crypto/serpent-sse2-x86_64-asm_64.S

## Purpose
This assembly file is the x86_64 SSE2 Serpent implementation, operating on eight blocks in parallel and supplying the baseline SIMD backend for the Serpent SSE2 glue driver.

## Important APIs and Data Structures
- Exported symbols: `__serpent_enc_blk_8way` and `serpent_dec_blk_8way`.
- Macro families cover S-boxes, inverse S-boxes, key injection, and linear transforms.
- Uses `CTX %rdi`, SSE registers `%xmm0`..`%xmm14`, and explicit transpose helpers to maintain a bit-sliced state.

## Control Flow
- The encrypt worker accepts an extra boolean `xor` flag and runs the full Serpent round schedule on eight packed blocks before optionally XORing output.
- The decrypt worker applies the inverse round schedule for the same packed width.
- This file does not implement mode wrappers; ECB/CBC sequencing is handled in C.

## Dependencies
- x86_64 kernel assembler environment with SSE2.
- Generic Serpent context layout and round-key schedule.
- Header-level wrappers from `serpent-sse2.h`.

## Integration Points
- Exposed through `serpent-sse2.h` on non-`CONFIG_X86_32` builds.
- Used by `serpent_sse2_glue.c` as the SIMD fast path beneath ECB and CBC mode wrappers.

## Risks
- The boolean XOR mode expands the callable surface and must stay synchronized with the inline wrappers in the header.
- Separate SSE2, AVX, and AVX2 implementations increase the chance of width-specific divergence.
- Bit-sliced vector code is difficult to modify safely without extensive test coverage.

## Test/Build Signals
- Build signal is successful x86_64 assembly and linkage.
- Functional testing should cover 8-block SIMD encrypt/decrypt, in-place operations through the C glue, and scalar equivalence.
