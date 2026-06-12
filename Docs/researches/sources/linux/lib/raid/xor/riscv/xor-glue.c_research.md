# Research: sources/linux/lib/raid/xor/riscv/xor-glue.c

## Purpose

Registers and wraps the RISC-V Vector XOR assembly routines for the generic XOR core.

## Important APIs and Data Structures

- Uses `DO_XOR_BLOCKS(vector_inner, xor_regs_2_, xor_regs_3_, xor_regs_4_, xor_regs_5_)`.
- Defines `xor_gen_vector()` and `xor_block_rvv`.

## Control Flow

- The wrapper enters `kernel_vector_begin()`, dispatches source chunks to assembly handlers, and exits with `kernel_vector_end()`.
- The assembly handlers consume byte length and buffer pointers directly.

## Dependencies

- Depends on `xor_impl.h` for `struct xor_block_template`, `DO_XOR_BLOCKS`, and registration with the core dispatcher.
- The exported implementation is selected or benchmarked by `xor-core.c`, then reached through the `xor_gen()` static call.
- Depends on `<asm/vector.h>`, `<asm/switch_to.h>`, and assembly prototypes for `xor_regs_*_`.

## Integration Points

- Registered by `riscv/xor_arch.h` when vector support is present.
- Bridges vector assembly in `xor.S` to the common template-selection framework.

## Risks

- `xor_gen()` callers require nonzero byte counts, 512-byte multiples, and at least 64-byte aligned buffers; low-level loops assume those constraints rather than checking them locally.
- SIMD and assembly variants must only execute after feature detection and inside the architecture's kernel vector/FPU critical section when required.
- Vector state must be enabled before calling the assembly routines.
- The raw assembly uses byte-granular vector lengths and assumes valid buffer ranges.

## Test and Build Signals

- Build signal is linkage against `xor_regs_*_` symbols.
- Runtime signal is RVV template correctness under `xor_kunit`.
