# Research: sources/linux/lib/raid/xor/arm/xor-neon.c

## Purpose

Compiles the generic 8-register XOR loops with ARM NEON vectorization enabled to provide the NEON inner implementation.

## Important APIs and Data Structures

- Includes `../xor-8regs.c` under `NO_TEMPLATE`.
- Defines `xor_gen_neon_inner()` through `__DO_XOR_BLOCKS(neon_inner, ...)`.

## Control Flow

- The generated inner function processes source vectors in groups of up to four and calls vectorized 2/3/4/5-source helpers.
- The loop structure is inherited from `xor-8regs.c`; this file only changes compiler options and exported wrapper shape.

## Dependencies

- Depends on `__ARM_NEON__`, `xor_impl.h`, `xor_arch.h`, and GCC tree-vectorization pragmas when built with GCC.
- Called only by `xor-neon-glue.c`.

## Integration Points

- Built with NEON/FPU flags while glue code remains responsible for kernel SIMD state.
- Integrates with ARM arch template registration as the NEON data path.

## Risks

- `xor_gen()` callers require nonzero byte counts, 512-byte multiples, and at least 64-byte aligned buffers; low-level loops assume those constraints rather than checking them locally.
- SIMD and assembly variants must only execute after feature detection and inside the architecture's kernel vector/FPU critical section when required.
- Compiler vectorization is part of the contract; changing flags or inlining rules may remove NEON code generation or introduce forbidden FPU use outside glue.

## Test and Build Signals

- Build fails intentionally if `__ARM_NEON__` is absent.
- Runtime signal is parity equality against the scalar reference under `xor_kunit`.
