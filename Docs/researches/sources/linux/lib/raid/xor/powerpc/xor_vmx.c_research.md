# Research: sources/linux/lib/raid/xor/powerpc/xor_vmx.c

## Purpose

Implements the PowerPC Altivec inner XOR loops using vector loads, XORs, and stores.

## Important APIs and Data Structures

- Defines `__xor_altivec_{2,3,4,5}` over `vector signed char` blocks.
- Exports `xor_gen_altivec_inner()` through `__DO_XOR_BLOCKS`.

## Control Flow

- Each helper processes four 16-byte vectors per loop.
- The two-source path XORs destination with one source; higher-source paths reduce multiple source vectors before storing the destination.

## Dependencies

- Depends on `<altivec.h>` outside sparse checking and `xor_vmx.h` for the inner entry prototype.
- Called by `xor_vmx_glue.c` inside an Altivec-enabled section.

## Integration Points

- Provides the compute kernel for `xor_block_altivec`.
- Sparse compatibility macros keep static analysis viable without real Altivec types.

## Risks

- `xor_gen()` callers require nonzero byte counts, 512-byte multiples, and at least 64-byte aligned buffers; low-level loops assume those constraints rather than checking them locally.
- SIMD and assembly variants must only execute after feature detection and inside the architecture's kernel vector/FPU critical section when required.
- Altivec instructions must not run unless glue has enabled kernel Altivec state.
- Vector type and sparse fallback definitions must preserve 16-byte lane behavior.

## Test and Build Signals

- Build signal is PowerPC Altivec compilation and sparse-friendly parsing.
- Runtime signal is KUnit parity success when the Altivec template is selected.
