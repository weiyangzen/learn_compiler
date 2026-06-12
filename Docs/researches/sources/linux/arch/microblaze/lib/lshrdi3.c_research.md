# Research: sources/linux/arch/microblaze/lib/lshrdi3.c

## Purpose
Implements unsigned 64-bit logical right shift for compiler-generated helper calls.

## Important APIs/Data Structures
Defines `long long __lshrdi3(long long u, word_type b)` using `DWunion`.

## Control Flow
The helper branches on whole-word vs sub-word shift counts, zero-fills the high bits, and merges the upper/lower word fragments appropriately.

## Dependencies
Depends on `libgcc.h` and exports `__lshrdi3`.

## Integration Points
Used by compiler-generated 64-bit logical shift operations.

## Risks
Bit propagation must remain unsigned; using signed semantics here would corrupt logical-shift behavior.

## Test/Build Signals
Build signal is the exported helper symbol.
