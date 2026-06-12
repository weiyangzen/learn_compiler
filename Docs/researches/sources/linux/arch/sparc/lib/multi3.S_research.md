# Research: sources/linux/arch/sparc/lib/multi3.S

## Purpose
Implements `__multi3`, the 128-bit multiply helper used on sparc64 when the compiler needs a software routine for wide integer multiplication.

## Important APIs/Data Structures
- Exported symbol: `__multi3`.
- Uses `ENTRY`/`ENDPROC` linkage macros from `<linux/linkage.h>`.
- Relies on `mulx`, shifts, and carry-propagating adds to assemble the wide product from 32-bit and 64-bit partial terms.

## Control Flow
- The routine splits operands into low and high 32-bit pieces.
- It computes low-low, cross, and high partial products with `mulx`.
- Carry adjustment logic normalizes the mixed-width sums and assembles the final wide result across output registers before `retl`.

## Dependencies
- Includes `<linux/export.h>` and `<linux/linkage.h>`.
- Assumes sparc64 integer multiply support (`mulx`) and SPARC V9 calling conventions.

## Integration Points
- Satisfies compiler-emitted runtime calls for 128-bit multiply in kernel code.
- Exported visibility allows modules or out-of-line helpers to reuse the same runtime primitive.

## Risks
- The implementation is compact and arithmetic-dense; carry propagation bugs would only show up on corner-case operands.
- Because the helper is compiler-facing, even rare failures can manifest widely in unrelated C code.

## Test/Build Signals
- Built as a standalone runtime primitive with one exported symbol.
- The use of `ENTRY`/`ENDPROC` and absence of memory side effects make arithmetic regression tests the primary validation signal.
