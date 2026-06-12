# Research: sources/linux/lib/raid/xor/x86/xor-mmx.c

## Purpose

Implements legacy x86 MMX XOR templates for Pentium II-style and Pentium-style scheduling.

## Important APIs and Data Structures

- Defines `xor_pII_mmx_{2,3,4,5}` and `xor_p5_mmx_*` helpers.
- Exports `xor_block_pII_mmx` and `xor_block_p5_mmx` through `DO_XOR_BLOCKS` wrappers and FPU-safe generation functions.

## Control Flow

- P-II routines process 128-byte blocks with unrolled MMX loads, `pxor`, and stores.
- P5 routines use a different 64-byte schedule tuned for older pipelines.
- Wrappers enter/leave kernel FPU state before MMX execution.

## Dependencies

- Depends on `xor_impl.h` for `struct xor_block_template`, `DO_XOR_BLOCKS`, and registration with the core dispatcher.
- The exported implementation is selected or benchmarked by `xor-core.c`, then reached through the `xor_gen()` static call.
- Depends on `<asm/fpu/api.h>` and 32-bit x86 MMX assembly constraints.

## Integration Points

- Registered by `x86/xor_arch.h` only when SSE/XMM is unavailable but MMX exists.
- Provides fallback optimized paths for older 32-bit x86 CPUs.

## Risks

- `xor_gen()` callers require nonzero byte counts, 512-byte multiples, and at least 64-byte aligned buffers; low-level loops assume those constraints rather than checking them locally.
- SIMD and assembly variants must only execute after feature detection and inside the architecture's kernel vector/FPU critical section when required.
- MMX state aliases x87 state, so FPU bracketing is mandatory.
- Some inline assembly works around old GCC operand limits; constraint edits can reintroduce register aliasing bugs.

## Test and Build Signals

- Build signal is successful 32-bit x86 MMX compilation.
- Runtime signal is KUnit parity success on MMX-only configurations.
