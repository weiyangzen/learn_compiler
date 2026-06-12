# Research: sources/libunwind/src/s390x/Gget_save_loc.c

## Purpose
Reports where selected preserved S390X registers are saved for the current frame. It focuses on the callee-saved subset rather than every architectural register.

## Important APIs/Data Structures
Main API is `unw_get_save_loc(unw_cursor_t *cursor, int reg, unw_save_loc_t *sloc)`. Important state is `c->dwarf.loc[]` and the public `UNW_SLT_*` save-location representation.

## Control Flow
Starts with `DWARF_NULL_LOC`, switches only on preserved GPRs `R6..R13` and `R15` plus preserved FPRs `F8..F15`, then classifies the resulting location as none, register, or memory.

## Dependencies
Depends on `unwind_i.h` and DWARF location helpers.

## Integration Points
Used by debugger-style tooling that wants saved-register provenance on S390X frames.

## Risks
Main risk is caller expectation mismatch because many non-preserved registers intentionally report `UNW_SLT_NONE`.

## Test/Build Signals
Runtime signal is useful saved-location results for ordinary S390X preserved registers across typical frames.
