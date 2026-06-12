# Research: sources/linux/lib/raid/xor/arm64/xor-neon-glue.c

## Purpose

Creates ARM64 SIMD-safe wrappers and templates for plain NEON and SHA3 `eor3` XOR implementations.

## Important APIs and Data Structures

- `XOR_TEMPLATE(neon)` and `XOR_TEMPLATE(eor3)` define `xor_gen_neon`, `xor_gen_eor3`, `xor_block_neon`, and `xor_block_eor3`.
- Wrappers call `xor_gen_*_inner()` from `xor-neon.c`.

## Control Flow

- Each wrapper enters `scoped_ksimd()`, executes the matching inner implementation, then leaves the SIMD section automatically.
- The template name is stringified so the core benchmark logs `neon` or `eor3`.

## Dependencies

- Depends on `xor_impl.h` for `struct xor_block_template`, `DO_XOR_BLOCKS`, and registration with the core dispatcher.
- The exported implementation is selected or benchmarked by `xor-core.c`, then reached through the `xor_gen()` static call.
- Depends on `<asm/simd.h>` and `xor-neon.h`.

## Integration Points

- Registered by `arm64/xor_arch.h` depending on `cpu_has_neon()` and the SHA3 feature bit.
- Separates SIMD state management from the vector-intrinsics implementation.

## Risks

- `xor_gen()` callers require nonzero byte counts, 512-byte multiples, and at least 64-byte aligned buffers; low-level loops assume those constraints rather than checking them locally.
- SIMD and assembly variants must only execute after feature detection and inside the architecture's kernel vector/FPU critical section when required.
- The `eor3` path must only be registered on CPUs advertising SHA3 or the inline instruction will trap.

## Test and Build Signals

- Build signal is successful ARM64 SIMD object linkage.
- Runtime signal is boot-time selection of `neon` or `eor3` and `xor_kunit` parity equality.
