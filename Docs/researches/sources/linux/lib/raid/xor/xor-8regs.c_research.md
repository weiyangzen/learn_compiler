# Research: sources/linux/lib/raid/xor/xor-8regs.c

## Purpose

Provides the simplest portable generic XOR template over eight words per loop.

## Important APIs and Data Structures

- Defines `xor_8regs_{2,3,4,5}` and `xor_block_8regs` unless `NO_TEMPLATE` is defined.
- Can be included by SIMD-vectorized code to reuse helper bodies without exporting the generic template.

## Control Flow

- Each helper computes `lines = bytes / sizeof(long) / 8`, XORs one to four source arrays directly into eight destination words, and advances all pointers.
- The outer `DO_XOR_BLOCKS` dispatcher chunks arbitrary source counts into calls with at most four sources.

## Dependencies

- Depends on `xor_impl.h` for `struct xor_block_template`, `DO_XOR_BLOCKS`, and registration with the core dispatcher.
- The exported implementation is selected or benchmarked by `xor-core.c`, then reached through the `xor_gen()` static call.

## Integration Points

- Used as a generic fallback and as source for ARM NEON vectorized inner code.
- Often becomes the temporary built-in default before calibration.

## Risks

- `xor_gen()` callers require nonzero byte counts, 512-byte multiples, and at least 64-byte aligned buffers; low-level loops assume those constraints rather than checking them locally.
- SIMD and assembly variants must only execute after feature detection and inside the architecture's kernel vector/FPU critical section when required.
- The file is both a normal translation unit and an includable implementation fragment; changes must preserve `NO_TEMPLATE` behavior.
- Direct `unsigned long` access assumes the core alignment contract.

## Test and Build Signals

- Build signal is generic C compilation and successful include under ARM NEON.
- Runtime signal is baseline parity correctness under KUnit.
