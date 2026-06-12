# Research: sources/linux/tools/perf/arch/s390/include/dwarf-regs-table.h

## Purpose
- Maps s390 DWARF register numbers to textual register names used by perf's DWARF register printer.

## Important APIs/Data Structures
- `s390_dwarf_regs / s390_regstr_tbl` is the exported static table when the include guard macro enables table definition.
- `REG_DWARFNUM_NAME()` is used where sparse DWARF numbers need explicit indexed entries.
- The table covers GPRs, floating-point registers, control registers, access registers, and PSW fields.

## Control Flow
- The file contributes data only when included with `DEFINE_DWARF_REGSTR_TABLE` or its local table guard active.
- Consumers index the table by DWARF register number and receive a string name for diagnostics and annotation.

## Dependencies
- Depends on DWARF register-number conventions for the target ABI.
- Included by perf's generic DWARF register support rather than compiled as a standalone translation unit.

## Integration Points
- Feeds register-name resolution in `tools/perf/util/dwarf-regs.c`.
- Supports unwind, annotation, and debug output that displays architecture register names.

## Risks
- Incorrect sparse indexes silently label the wrong DWARF register.
- Architecture ABI revisions can require table updates that are not caught by normal compilation.

## Test/Build Signals
- Build signal is successful inclusion in the DWARF register helper.
- Functional signal is correct register names in unwind diagnostics and DWARF-register tests.
