# Research: sources/linux/lib/raid/xor/x86/xor-avx.c

## Purpose

Implements x86 AVX XOR kernels and a kernel-FPU-safe template wrapper.

## Important APIs and Data Structures

- Defines `xor_avx_{2,3,4,5}` over 512-byte chunks using YMM registers.
- Creates `xor_gen_avx_inner()` and `xor_block_avx`.

## Control Flow

- Each helper loops over `bytes >> 9` 512-byte blocks, loads 16 YMM vectors from sources, XORs in destination and other sources, stores destination vectors, and advances pointers.
- The public wrapper brackets inner dispatch with `kernel_fpu_begin/end()`.

## Dependencies

- Depends on `xor_impl.h` for `struct xor_block_template`, `DO_XOR_BLOCKS`, and registration with the core dispatcher.
- The exported implementation is selected or benchmarked by `xor-core.c`, then reached through the `xor_gen()` static call.
- Depends on `<asm/fpu/api.h>` and AVX inline assembly.

## Integration Points

- Forced by `x86/xor_arch.h` when AVX and OSXSAVE are present.
- Bypasses benchmarking because the x86 policy treats AVX as best.

## Risks

- `xor_gen()` callers require nonzero byte counts, 512-byte multiples, and at least 64-byte aligned buffers; low-level loops assume those constraints rather than checking them locally.
- SIMD and assembly variants must only execute after feature detection and inside the architecture's kernel vector/FPU critical section when required.
- The feature check is named AVX, not AVX2; instruction usage must stay within the guaranteed set.
- YMM state use requires correct kernel FPU bracketing and OSXSAVE support.

## Test and Build Signals

- Build signal is x86 assembler acceptance of AVX mnemonics.
- Runtime signal is automatic `avx` selection and `xor_kunit` correctness.
