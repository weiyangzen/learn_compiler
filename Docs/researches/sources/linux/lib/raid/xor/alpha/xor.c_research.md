# Research: sources/linux/lib/raid/xor/alpha/xor.c

## Purpose

Provides Alpha EV5/EV6 hand-scheduled XOR parity routines and exports them as core XOR templates.

## Important APIs and Data Structures

- Declares `xor_alpha_{2,3,4,5}` and `xor_alpha_prefetch_{2,3,4,5}` assembly entry points.
- Builds `xor_block_alpha` and `xor_block_alpha_prefetch` via `DO_XOR_BLOCKS`.

## Control Flow

- Each entry converts bytes to 64-byte lines, loads destination and source cache-line chunks, XORs two to five streams, stores back to the destination, and advances pointers.
- Prefetch variants are selected separately so EV6 cold-cache behavior can be handled by `xor_arch.h`.

## Dependencies

- Depends on `xor_impl.h` for `struct xor_block_template`, `DO_XOR_BLOCKS`, and registration with the core dispatcher.
- The exported implementation is selected or benchmarked by `xor-core.c`, then reached through the `xor_gen()` static call.
- Includes `xor_arch.h` for Alpha-specific registration policy and `asm/special_insns.h` indirectly through that header.

## Integration Points

- Registers with `xor-core.c` either for benchmarked selection or forced EV6 use.
- The code is architecture-local and depends on Alpha calling conventions for the inline assembly symbols.

## Risks

- `xor_gen()` callers require nonzero byte counts, 512-byte multiples, and at least 64-byte aligned buffers; low-level loops assume those constraints rather than checking them locally.
- SIMD and assembly variants must only execute after feature detection and inside the architecture's kernel vector/FPU critical section when required.
- Register scheduling and line-size assumptions are embedded in string assembly, so small edits can silently corrupt data or hurt Alpha-specific performance.

## Test and Build Signals

- Build signal is successful Alpha compilation of the inline assembly and template symbols.
- Runtime signal is `xor_kunit` parity equality plus boot logs selecting either `alpha` or `alpha_prefetch` on supported Alpha CPUs.
