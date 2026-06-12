# Research: sources/linux/tools/include/asm-generic/bitops/arch_hweight.h

## Purpose

`arch_hweight.h` provides generic architecture hooks for population-count operations in tools code.

## Important APIs and Data Structures

- `__arch_hweight32()`, `__arch_hweight16()`, `__arch_hweight8()`, and `__arch_hweight64()` return the number of set bits in values of different widths.
- Each wrapper delegates to the software helpers `__sw_hweight*()`.

## Control Flow

All functions are inline pass-through wrappers from architecture hook names to generic software implementations.

## Dependencies

It depends on asm types and on `__sw_hweight32`, `__sw_hweight16`, `__sw_hweight8`, and `__sw_hweight64` being declared by the surrounding hweight include path.

## Integration Points

The generic `hweight.h` layer can call these architecture hooks while still using portable software implementations in the tools tree.

## Risks

No hardware popcount acceleration is used here; performance depends on the software helpers. Include ordering must provide the `__sw_hweight*` declarations.

## Test and Build Signals

Compile success through `hweight.h` verifies include ordering. Functional checks should compare counts for zero, all-ones, and sparse bit patterns across 8/16/32/64-bit helpers.
