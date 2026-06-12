# Research: sources/linux/lib/raid/xor/xor-32regs-prefetch.c

## Purpose

Provides the generic 32-register-style XOR template with software prefetching.

## Important APIs and Data Structures

- Defines `xor_32regs_p_{2,3,4,5}` and `xor_block_32regs_p`.
- Uses `prefetchw()` for destination and `prefetch()` for sources.

## Control Flow

- Each helper prefetches the current and next eight-word line, loads destination words into local registers, XORs one to four source lines, stores back, and advances.
- The `once_more` label handles the final prefetched line without over-prefetching.

## Dependencies

- Depends on `xor_impl.h` for `struct xor_block_template`, `DO_XOR_BLOCKS`, and registration with the core dispatcher.
- The exported implementation is selected or benchmarked by `xor-core.c`, then reached through the `xor_gen()` static call.
- Depends on `<linux/prefetch.h>`.

## Integration Points

- Registered by generic `arch_xor_init()` or architecture headers that include generic prefetch templates.
- Used as a portable benchmark candidate and fallback.

## Risks

- `xor_gen()` callers require nonzero byte counts, 512-byte multiples, and at least 64-byte aligned buffers; low-level loops assume those constraints rather than checking them locally.
- SIMD and assembly variants must only execute after feature detection and inside the architecture's kernel vector/FPU critical section when required.
- The `lines = ... - 1` plus `goto once_more` control flow is sensitive to minimum length assumptions.
- Prefetch can help or hurt depending on cache behavior.

## Test and Build Signals

- Build signal is portable C compilation on architectures supporting generic templates.
- Runtime signal is benchmark speed logging and KUnit parity equality.
