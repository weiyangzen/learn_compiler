# Research: sources/linux/arch/alpha/include/asm/asm-prototypes.h

## Purpose
This header centralizes Alpha-specific assembly-visible or assembly-implemented function prototypes that are needed by generic declaration aggregation and by C code calling low-level Alpha helpers.

## Important APIs/data structures
- Includes Alpha-specific interfaces from `asm/checksum.h`, `asm/console.h`, `asm/page.h`, `asm/string.h`, and `linux/uaccess.h` before including `asm-generic/asm-prototypes.h`.
- Declares software division/remainder helpers: `__divl`, `__reml`, `__divq`, `__remq`, `__divlu`, `__remlu`, `__divqu`, `__remqu`.
- Declares `__udiv_qrnnd(...)` for quotient/remainder splitting.

## Control flow
No runtime logic exists here. Its effect is compile-time: ensure consumers see the right prototypes for Alpha helper routines and the generic prototype bundle.

## Dependencies
- Alpha checksum, console, page, and string declarations.
- Generic asm prototype aggregation.

## Integration points
- Used by translation units that need Alpha low-level helper prototypes without manually including many separate headers.
- Bridges assembly helper implementations with C callers.

## Risks
- Missing or mismatched prototypes here would surface as type mismatches or implicit-declaration issues around low-level helpers.
- Inclusion order matters because the header intentionally layers Alpha-specific declarations before generic ones.

## Test/build signals
- Validation is by successful compilation of code paths using the declared helpers and by absence of duplicate/conflicting prototype warnings.
