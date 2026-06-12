# Research: sources/linux/lib/raid/xor/sparc/xor-sparc64-glue.c

## Purpose

Defines SPARC64 VIS and Niagara XOR templates around assembly entry points.

## Important APIs and Data Structures

- Declares `xor_vis_{2,3,4,5}` and `xor_niagara_{2,3,4,5}`.
- Creates `xor_block_VIS` and `xor_block_niagara` with `DO_XOR_BLOCKS`.

## Control Flow

- The generated C dispatchers group source counts and call the matching assembly routine.
- Actual VIS/Niagara loops live in `xor-sparc64.S`; this file provides template objects and linkage.

## Dependencies

- Depends on `xor_impl.h` for `struct xor_block_template`, `DO_XOR_BLOCKS`, and registration with the core dispatcher.
- The exported implementation is selected or benchmarked by `xor-core.c`, then reached through the `xor_gen()` static call.
- Depends on `sparc/xor_arch.h` for selection policy.

## Integration Points

- Forced by `sparc/xor_arch.h` to VIS on most sparc64 systems or Niagara on matching sun4v chips.
- Connects assembly symbols to `xor-core.c`.

## Risks

- `xor_gen()` callers require nonzero byte counts, 512-byte multiples, and at least 64-byte aligned buffers; low-level loops assume those constraints rather than checking them locally.
- SIMD and assembly variants must only execute after feature detection and inside the architecture's kernel vector/FPU critical section when required.
- Prototype mismatch with assembly entry points would corrupt argument registers.
- Forced selection means VIS/Niagara feature policy must be correct.

## Test and Build Signals

- Build signal is successful sparc64 C/assembly linkage.
- Runtime signal is automatic use of `VIS` or `Niagara` and KUnit parity correctness.
