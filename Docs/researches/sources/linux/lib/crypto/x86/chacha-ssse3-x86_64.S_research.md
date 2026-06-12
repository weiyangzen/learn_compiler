# Research: sources/linux/lib/crypto/x86/chacha-ssse3-x86_64.S

## Purpose
This assembly file implements baseline x86_64 SSSE3 ChaCha and HChaCha kernels. It provides single-block ChaCha, four-block ChaCha, and HChaCha output generation for CPUs without the newer AVX2/AVX512VL paths.

## Important APIs/Data Structures
Exported symbols are `chacha_block_xor_ssse3()`, `chacha_4block_xor_ssse3()`, and `hchacha_block_ssse3()`. A local `chacha_permute` function performs one-block ChaCha permutation for the single-block and HChaCha paths. Inputs follow `x86/chacha.h` declarations and operate on `struct chacha_state` word layout.

## Control Flow
`chacha_permute` performs `nrounds / 2` double rounds over one state. `chacha_block_xor_ssse3()` adds the original state, XORs one block of keystream with source, and uses a tail path for partial lengths. `hchacha_block_ssse3()` runs the permutation and writes the HChaCha output words. `chacha_4block_xor_ssse3()` arranges four counters in parallel, runs vectorized double rounds, adds original state, and handles full or partial output.

## Dependencies
The code depends on SSSE3/SSE XMM instructions, x86_64 calling convention, and `<linux/linkage.h>`. It assumes the dispatcher has entered a valid kernel FPU context.

## Integration Points
`x86/chacha.h` uses SSSE3 once `chacha_use_simd` is enabled and uses it as fallback below AVX2/AVX512VL thresholds. It is also the architecture implementation for HChaCha when SIMD is available.

## Risks
Single-block and four-block functions have different counter/state layouts and tail paths; regressions often occur around `bytes <= CHACHA_BLOCK_SIZE` fallback boundaries or partial final blocks. HChaCha output word selection must match the generic implementation exactly.

## Test/Build Signals
Build success confirms symbol/linkage availability. Runtime ChaCha and XChaCha/HChaCha tests across short, exactly-one-block, and multi-block lengths validate this file; failures isolated to older SIMD CPUs likely point here.
