# Research: sources/linux/tools/perf/arch/arm/include/dwarf-regs-table.h

## Purpose
Provides ARM DWARF register name strings for perf's DWARF register lookup code.

## Important APIs/Data Structures
- When `DEFINE_DWARF_REGSTR_TABLE` is defined, `arm_regstr_tbl[]` maps ARM register indices to strings from `%r0` through `%pc`.

## Control Flow
The table is conditionally emitted only in translation units that define `DEFINE_DWARF_REGSTR_TABLE`, avoiding multiple definitions.

## Dependencies
Included by `perf/util/dwarf-regs.c` according to the source comment.

## Integration Points
Supports user-facing/register-name conversion during DWARF unwind and reporting on ARM.

## Risks
Ordering must match ARM DWARF/perf register numbering. Any mismatch produces incorrect register names rather than build errors.

## Test/Build Signals
DWARF unwind support and register-name tests/reports on ARM validate the table indirectly.
