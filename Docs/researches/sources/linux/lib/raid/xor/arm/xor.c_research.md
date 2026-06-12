# Research: sources/linux/lib/raid/xor/arm/xor.c

## Purpose

Implements ARM scalar assembly-assisted XOR templates using fixed general registers and LDM/STM bursts.

## Important APIs and Data Structures

- Defines `xor_arm4regs_{2,3,4,5}` and `xor_block_arm4regs`.
- Uses macros `GET_BLOCK_*`, `XOR_BLOCK_*`, and `PUT_BLOCK_*` for register-block transfers.

## Control Flow

- For two and three sources, the loop processes four `unsigned long` words per iteration; for four and five sources it processes two words to fit register pressure.
- Each iteration loads destination words, XORs each source block in order, stores the result, and advances pointers via inline assembly constraints.

## Dependencies

- Depends on `xor_impl.h` for `struct xor_block_template`, `DO_XOR_BLOCKS`, and registration with the core dispatcher.
- The exported implementation is selected or benchmarked by `xor-core.c`, then reached through the `xor_gen()` static call.
- Relies on ARM register names such as `r4`, `r5`, `r6`, `r8`, `r9`, `ip`, and `lr`.

## Integration Points

- Registered by `arm/xor_arch.h` alongside generic templates and optional NEON.
- Used when benchmarking selects `arm4regs` or as a non-NEON fallback.

## Risks

- `xor_gen()` callers require nonzero byte counts, 512-byte multiples, and at least 64-byte aligned buffers; low-level loops assume those constraints rather than checking them locally.
- SIMD and assembly variants must only execute after feature detection and inside the architecture's kernel vector/FPU critical section when required.
- Fixed register variables and use of `lr`/`ip` make ABI and compiler constraint mistakes especially dangerous.

## Test and Build Signals

- Build signal is ARM compilation without inline-assembly register conflicts.
- Runtime signal is correct output across 1-64 source buffers in `xor_kunit`.
