# Research: sources/libunwind/src/dwarf/Lexpr.c

## Purpose
Builds the local-only translation unit for DWARF expression evaluation by including the generic implementation under the local libunwind configuration.

## Important APIs/Data Structures
The file includes `<libunwind.h>` and `Gexpr.c`, so it materializes the same `dwarf_eval_expr()` and `dwarf_stack_aligned()` logic in the local-build context.

## Control Flow
There is no independent runtime logic. The substantive control flow is inherited from `Gexpr.c`; this file’s responsibility is to compile that logic with the correct local symbol namespace and configuration.

## Dependencies
Depends on `libunwind.h` and `Gexpr.c`.

## Integration Points
Part of libunwind’s pattern of generating local (`L*`) and generic/shared (`G*`) objects from the same implementation source. It ensures the local library gets DWARF expression support without duplicating code manually.

## Risks
Because it is an include-wrapper, maintenance risk is mostly about hidden coupling: changes in `Gexpr.c` automatically affect this translation unit, which can surprise reviewers if they only inspect `Lexpr.c`.

## Test/Build Signals
Any local unwind test that exercises DWARF expressions validates this file indirectly. Compilation also confirms the include-based instantiation remains viable.
