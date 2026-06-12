# Research: sources/linux/lib/raid/xor/xor-32regs.c

## Purpose

Provides a portable generic XOR template that keeps eight destination words in C locals before storing.

## Important APIs and Data Structures

- Defines `xor_32regs_{2,3,4,5}` and `xor_block_32regs`.
- Uses `DO_XOR_BLOCKS(32regs, ...)`.

## Control Flow

- For each eight-word line, the helper loads destination words into local register variables, XORs each source word group into those locals, writes all words back, and advances pointers.
- Source counts above four are handled by the generated outer dispatcher in repeated chunks.

## Dependencies

- Depends on `xor_impl.h` for `struct xor_block_template`, `DO_XOR_BLOCKS`, and registration with the core dispatcher.
- The exported implementation is selected or benchmarked by `xor-core.c`, then reached through the `xor_gen()` static call.

## Integration Points

- Registered by default generic initialization and many architecture-specific initializers.
- Serves as a scalar fallback and benchmark candidate.

## Risks

- `xor_gen()` callers require nonzero byte counts, 512-byte multiples, and at least 64-byte aligned buffers; low-level loops assume those constraints rather than checking them locally.
- SIMD and assembly variants must only execute after feature detection and inside the architecture's kernel vector/FPU critical section when required.
- The name reflects expected register allocation, but actual compiler output can vary by architecture and optimization level.

## Test and Build Signals

- Build signal is generic C compilation.
- Runtime signal is calibration output and successful KUnit comparisons.
