# Research: sources/libunwind/src/riscv/Gget_save_loc.c

## Purpose
Reports where a RISC-V register’s saved value lives for the current frame, translating internal DWARF locations into public `unw_save_loc_t`.

## Important APIs/Data Structures
Main API is `unw_get_save_loc(unw_cursor_t *cursor, int reg, unw_save_loc_t *sloc)`. Important state is `c->dwarf.loc[]` and the `UNW_SLT_*` variants.

## Control Flow
Maps supported integer registers `X1..X31` plus `PC` into the DWARF location array, defaults other registers to `DWARF_NULL_LOC`, then classifies the location as none, register, or memory depending on build mode and DWARF location type.

## Dependencies
Depends on `unwind_i.h` and DWARF location helpers such as `DWARF_IS_NULL_LOC`, `DWARF_IS_REG_LOC`, and `DWARF_GET_LOC`.

## Integration Points
Used by debugger-style tooling that wants saved-register provenance without re-running unwind rules.

## Risks
Main risk is intentional incompleteness: unsupported registers, especially outside the modeled scalar set, quietly report `UNW_SLT_NONE`.

## Test/Build Signals
Runtime signal is correct classification of saved integer-register locations across ordinary RISC-V frames.
