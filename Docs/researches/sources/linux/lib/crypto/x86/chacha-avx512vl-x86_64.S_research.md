# Research: sources/linux/lib/crypto/x86/chacha-avx512vl-x86_64.S

## Purpose
This x86_64 assembly file provides AVX512VL ChaCha XOR kernels for 2, 4, and 8 blocks. It is the highest-tier ChaCha SIMD path selected by the x86 dispatcher when AVX512VL and supporting features are present.

## Important APIs/Data Structures
Exported symbols are `chacha_2block_xor_avx512vl()`, `chacha_4block_xor_avx512vl()`, and `chacha_8block_xor_avx512vl()`. They share the same ABI as the AVX2 kernels: ChaCha state pointer, destination, source, byte count, and round count. The implementation uses AVX512VL/BW-style vector operations and mask/tail handling.

## Control Flow
Each function initializes vectorized ChaCha state lanes, performs double-round loops controlled by the provided round count, adds the original state back to produce keystream blocks, and XORs with source data. Full blocks use vector loads/stores; tail labels handle lengths shorter than the kernel width. `vzeroupper` clears upper vector state before return.

## Dependencies
The file depends on AVX512VL and related instructions, x86_64 ABI, and `<linux/linkage.h>`. Dispatch in `chacha.h` also requires AVX/AVX2 xstate support and AVX512BW for `kmovq` usage.

## Integration Points
`x86/chacha.h` uses these functions first when `chacha_use_avx512vl` is enabled, choosing 8-block, 4-block, or 2-block calls based on remaining bytes. Higher-level state counter advancement happens in the C dispatcher.

## Risks
AVX512 feature gating must be exact because illegal instructions would fault. Tail handling is sensitive to off-by-one length checks. As with other SIMD kernels, source/destination overlap expectations must match the generic ChaCha XOR API.

## Test/Build Signals
Assembler success validates instruction encoding under the selected assembler. Runtime ChaCha KATs across lengths around 64, 128, 256, and 512 bytes should validate dispatch boundaries and partial-tail behavior on AVX512-capable hardware.
