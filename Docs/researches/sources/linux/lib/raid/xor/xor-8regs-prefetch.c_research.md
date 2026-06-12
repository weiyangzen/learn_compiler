# Research: sources/linux/lib/raid/xor/xor-8regs-prefetch.c

## Purpose

Provides the generic direct-memory XOR template with prefetching.

## Important APIs and Data Structures

- Defines `xor_8regs_p_{2,3,4,5}` and `xor_block_8regs_p`.
- Uses `prefetchw()` and `prefetch()` around eight-word loops.

## Control Flow

- Each loop prefetches the next line, XORs source words directly into destination memory for the current line, advances pointers, and handles the last prefetched line with `once_more`.
- The generated dispatcher repeats this for source groups of up to four.

## Dependencies

- Depends on `xor_impl.h` for `struct xor_block_template`, `DO_XOR_BLOCKS`, and registration with the core dispatcher.
- The exported implementation is selected or benchmarked by `xor-core.c`, then reached through the `xor_gen()` static call.
- Depends on `<linux/prefetch.h>`.

## Integration Points

- Registered by generic initialization and several architecture-specific policies.
- Provides a simple prefetching scalar candidate for calibration.

## Risks

- `xor_gen()` callers require nonzero byte counts, 512-byte multiples, and at least 64-byte aligned buffers; low-level loops assume those constraints rather than checking them locally.
- SIMD and assembly variants must only execute after feature detection and inside the architecture's kernel vector/FPU critical section when required.
- The final-line control flow relies on a positive line count after subtracting one.
- Direct memory updates expose performance sensitivity to store-forwarding and cache behavior.

## Test and Build Signals

- Build signal is portable C compilation.
- Runtime signal is KUnit correctness and benchmark speed logs.
