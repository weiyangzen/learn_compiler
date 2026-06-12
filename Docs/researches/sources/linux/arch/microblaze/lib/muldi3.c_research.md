# Research: sources/linux/arch/microblaze/lib/muldi3.c

## Purpose
Implements 64-bit multiplication using 32-bit partial products.

## Important APIs/Data Structures
Defines `long long __muldi3(long long u, long long v)`, helper macros such as `umul_ppmm`, and `DWunion`-based split-word arithmetic.

## Control Flow
The function multiplies the low halves into an initial 64-bit partial result, then adds the cross products of low/high halves into the high word to complete the full-width product.

## Dependencies
Depends on `libgcc.h` and exports `__muldi3`.

## Integration Points
Used by compiler-generated 64-bit multiply operations.

## Risks
Carry propagation across the partial products must be exact. The helper macros are low-level and tightly coupled to 32-bit word assumptions.

## Test/Build Signals
Build signal is the exported symbol.
