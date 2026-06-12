# Research: sources/linux/tools/perf/arch/arm64/include/dwarf-regs-table.h

## Purpose
Provides AArch64 DWARF register name strings for perf's DWARF register lookup code.

## Important APIs/Data Structures
- When `DEFINE_DWARF_REGSTR_TABLE` is defined, `aarch64_regstr_tbl[]` maps x0-x29, link register, and stack pointer names.

## Control Flow
The table is conditionally emitted into the including source, matching the pattern used by common DWARF register code.

## Dependencies
Included by `perf/util/dwarf-regs.c` according to the source comment.

## Integration Points
Used for register name display and lookup during AArch64 DWARF unwinding/reporting.

## Risks
The table omits PC because AArch64 perf/UAPI handling treats PC outside this string list; ordering must match expected DWARF register numbering.

## Test/Build Signals
AArch64 DWARF unwind support and register-name output validate this table indirectly.
