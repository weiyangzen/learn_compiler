# Research: sources/linux/lib/raid/xor/sparc/xor-sparc32.c

## Purpose

Implements SPARC32 XOR using `ldd`/`std` doubleword load/store inline assembly.

## Important APIs and Data Structures

- Defines `sparc_{2,3,4,5}` and `xor_block_SPARC`.
- Uses `DO_XOR_BLOCKS(sparc32, ...)`.

## Control Flow

- Each loop processes eight `long` words per iteration by loading destination and source doublewords into global/out/local registers, XORing, storing, and advancing pointers.
- Higher-source variants interleave source loads with XORs to manage register pressure.

## Dependencies

- Depends on `xor_impl.h` for `struct xor_block_template`, `DO_XOR_BLOCKS`, and registration with the core dispatcher.
- The exported implementation is selected or benchmarked by `xor-core.c`, then reached through the `xor_gen()` static call.
- Relies on SPARC register names and inline assembly clobber lists.

## Integration Points

- Registered by `sparc/xor_arch.h` for non-sparc64 builds.
- Competes with generic scalar templates during calibration.

## Risks

- `xor_gen()` callers require nonzero byte counts, 512-byte multiples, and at least 64-byte aligned buffers; low-level loops assume those constraints rather than checking them locally.
- SIMD and assembly variants must only execute after feature detection and inside the architecture's kernel vector/FPU critical section when required.
- Incorrect clobbers can break compiler assumptions around SPARC register windows.
- The loops assume aligned full blocks supplied by the XOR core.

## Test and Build Signals

- Build signal is SPARC32 assembly compilation.
- Runtime signal is successful XOR calibration and KUnit parity checks.
