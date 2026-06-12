# Research: sources/linux/arch/sparc/lib/strncmp_64.S

## Purpose
Provides a compact sparc64 implementation of `strncmp`, optimized for straightforward byte-wise comparison with a positive-length guard.

## Important APIs/Data Structures
- Exported symbol: `strncmp`.
- Uses `ASI_PNF` for the first source load, then standard byte loads afterward.
- Inputs are the usual `(s1, s2, n)` in `%o0-%o2`.

## Control Flow
- If `n <= 0`, the function returns zero immediately.
- Otherwise it loads the current source byte, increments both pointers, checks for NUL, compares the bytes, decrements the remaining count, and loops while bytes match and the length budget remains.
- The common exit computes and returns `s1_byte - s2_byte`.

## Dependencies
- Includes `<linux/export.h>`, `<linux/linkage.h>`, and `<asm/asi.h>`.
- Depends on sparc64 alternate-space load behavior and V9 branch instructions.

## Integration Points
- Serves as the sparc64 replacement for generic `strncmp`.
- Exported visibility aligns it with other architecture string primitives.

## Risks
- The specialized first-byte ASI load means maintenance must respect memory-access semantics beyond a plain `ldub`.
- The implementation is short, but an incorrect branch condition would alter API-visible results for zero-length or NUL-terminated comparisons.

## Test/Build Signals
- Single exported entry point with a simple loop structure.
- The main behavioral checkpoints are zero-length input, mismatch before NUL, and exact-match termination on either NUL or count exhaustion.
