# Research: sources/linux/tools/perf/arch/xtensa/include/dwarf-regs-table.h

## Purpose
This header supplies the Xtensa DWARF register-name table used by perf's DWARF register lookup code.

## Important APIs/Data Structures
- Under `DEFINE_DWARF_REGSTR_TABLE`, it defines `static const char * const xtensa_regstr_tbl[]`.
- The table maps register indices to names `a0` through `a15`.

## Control Flow
There is no runtime control flow. The table is conditionally emitted only for the translation unit that defines `DEFINE_DWARF_REGSTR_TABLE`.

## Dependencies
The header is designed to be included by perf's DWARF register implementation. It relies on the including file to provide the surrounding lookup logic.

## Integration Points
Xtensa perf DWARF register resolution uses this table to convert DWARF register numbers into textual register names for tooling and diagnostics.

## Risks
Only the 16 `a` registers are represented here. If the Xtensa DWARF mapping needs additional architectural registers, this table must be extended consistently with the lookup code.

## Test/Build Signals
Build signal is successful Xtensa perf DWARF register compilation when `DEFINE_DWARF_REGSTR_TABLE` is used. Runtime signal is correct formatting of Xtensa register names in DWARF-related perf paths.
