# Research: sources/linux/lib/crypto/x86/chacha-avx2-x86_64.S

## Purpose
This x86_64 assembly file implements AVX2 ChaCha XOR kernels that process 2, 4, or 8 blocks per call. It accelerates stream generation and XOR for ChaCha encryption/decryption while supporting partial final lengths.

## Important APIs/Data Structures
Exported symbols are `chacha_2block_xor_avx2()`, `chacha_4block_xor_avx2()`, and `chacha_8block_xor_avx2()`. Each takes a `struct chacha_state`, destination, source, byte length, and round count as declared in `x86/chacha.h`. The state words include constants, key, counter, and nonce; the assembly creates parallel vectors with incremented counters for each block lane.

## Control Flow
Each entry initializes vector registers from the ChaCha state, broadcasts or arranges state words across 2/4/8 block lanes, then runs `nrounds / 2` double-round iterations. After adding the original state back, it XORs generated keystream with source bytes and writes destination. Full vector-width stores are used when enough bytes remain; tail labels handle partial output by copying only requested bytes. `vzeroupper` is executed before returning from AVX paths.

## Dependencies
The implementation depends on AVX and AVX2 instructions, x86_64 ABI calling convention, and `<linux/linkage.h>`. It assumes the caller has entered a kernel FPU section and that AVX/YMM xstate is available.

## Integration Points
`x86/chacha.h` dispatches to these functions when AVX2 is enabled and the message is large enough. The header updates `state->x[12]` after calls; the assembly itself computes block-local counters but does not own the high-level stream position contract.

## Risks
Counter lane construction and partial-tail XOR are the most error-prone parts. The call receives the remaining byte count even for multi-block functions, so tail checks must never read or write past `len`. AVX2 dispatch must not run without xstate support or FPU context.

## Test/Build Signals
Assembly build success checks syntax and symbol definitions. ChaCha known-answer tests, multi-length tests, and overlap/tail tests should catch round, counter, and partial-output errors. Missing `vzeroupper` would tend to show as performance degradation or SIMD transition issues.
