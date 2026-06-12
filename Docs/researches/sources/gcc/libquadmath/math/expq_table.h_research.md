# Research: sources/gcc/libquadmath/math/expq_table.h

## Purpose
Supplies the precomputed lookup table used by `expq` for two-stage argument reduction and reconstruction of `e^x`.

## Important APIs/Data Structures
- Static data object: `static const __float128 __expq_table[]`.
- Layout macros: `T_EXPL_ARG1`, `T_EXPL_ARG2`, `T_EXPL_RES1`, `T_EXPL_RES2`.
- Embedded contract in comments: argument tables store split values close to `i/256` and `i/32768`; result tables store exact-ish exponentials with low mantissa bits zeroed.

## Control Flow
There is no executable control flow in the header. Its logical flow is structural: the first table pair holds argument reductions, the second pair holds corresponding exponentials, and the macros mark the zero-centered offsets that `expq.c` uses for positive and negative indices.

## Dependencies
Consumed by `expq.c`; depends on `__float128` constant syntax and compilation through the quadmath implementation headers.

## Integration Points
This file is tightly coupled to `expq.c` and effectively part of that function’s algorithm. The macro offsets and exact ordering must remain synchronized with the table-index arithmetic in the `.c` file.

## Risks
Any reordering, truncation, or constant corruption here breaks `expq` silently and broadly. Because the table is large and opaque, review risk is high unless changes are generated and validated mechanically.

## Test/Build Signals
No tests are embedded. Build success only proves the table parses; correctness must be inferred from `expq` behavior and external numerical validation.
