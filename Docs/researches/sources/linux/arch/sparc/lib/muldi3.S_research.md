# Research: sources/linux/arch/sparc/lib/muldi3.S

## Purpose
Supplies the software helper `__muldi3` for 64-bit multiplication on 32-bit SPARC targets that do not have a single native instruction sequence for the full operation.

## Important APIs/Data Structures
- Exported symbol: `__muldi3`.
- Uses `%y`, `mulscc`, and `umul` to combine signed partial products.
- Operates on the standard libgcc-style split 64-bit argument convention across input registers.

## Control Flow
- The function creates a stack frame with `save`, seeds `%y` with one operand word, and runs a fixed `mulscc` chain to compute a cross-product.
- It reads `%y` for the low partial result, then computes two unsigned 32-bit products with `umul`.
- The partial sums are accumulated into the final high and low result words before `restore` returns them.

## Dependencies
- Includes `<linux/export.h>`.
- Depends on classic SPARC multiply-step instructions and ABI register conventions.

## Integration Points
- Provides the compiler/runtime helper used when C code emits 64-bit multiply on SPARC32.
- Exporting the symbol lets kernel code and modules satisfy references without pulling in userspace runtime objects.

## Risks
- This code is correctness-critical but opaque: argument packing, signedness handling, and `%y` timing are easy to misread.
- Any attempt to modernize instruction sequences must preserve exact ABI-visible result placement.

## Test/Build Signals
- Single exported helper with no internal branches beyond the fixed multiply sequence.
- Presence in the SPARC lib directory indicates it is a compiler support primitive, so arithmetic self-tests and linkage coverage are the main quality signals.
