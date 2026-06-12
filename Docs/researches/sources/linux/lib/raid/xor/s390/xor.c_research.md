# Research: sources/linux/lib/raid/xor/s390/xor.c

## Purpose

Implements s390 RAID XOR using the hardware `xc` instruction and forces it as the architecture implementation.

## Important APIs and Data Structures

- Defines `xor_xc_{2,3,4,5}` and `xor_block_xc`.
- Uses `DO_XOR_BLOCKS(xc, ...)` to expose `xor_gen_xc`.

## Control Flow

- Each helper subtracts one from the byte count, processes 256-byte chunks with repeated `xc`, handles the tail through `exrl`, and returns.
- Multi-source variants apply `xc` to the destination against each source in sequence.

## Dependencies

- Depends on `xor_impl.h` for `struct xor_block_template`, `DO_XOR_BLOCKS`, and registration with the core dispatcher.
- The exported implementation is selected or benchmarked by `xor-core.c`, then reached through the `xor_gen()` static call.
- Depends on s390 inline assembly constraints and condition-code clobbers.

## Integration Points

- Forced by `s390/xor_arch.h`, bypassing generic benchmarking.
- Feeds `xor_gen()` through the static call after `xor_force()`.

## Risks

- `xor_gen()` callers require nonzero byte counts, 512-byte multiples, and at least 64-byte aligned buffers; low-level loops assume those constraints rather than checking them locally.
- SIMD and assembly variants must only execute after feature detection and inside the architecture's kernel vector/FPU critical section when required.
- The `exrl` tail handling is delicate and relies on exact instruction layout.
- Because s390 forces this template, any bug affects all XOR users on the architecture.

## Test and Build Signals

- Build signal is successful s390 assembly constraint compilation.
- Runtime signal is boot log automatically using `xc` and KUnit parity correctness.
