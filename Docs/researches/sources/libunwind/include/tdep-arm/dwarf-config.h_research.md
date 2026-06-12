# Research: sources/libunwind/include/tdep-arm/dwarf-config.h

## Purpose
Supplies ARM-specific DWARF register and location configuration for the generic unwind engine.

## Important APIs/Data Structures
- `DWARF_NUM_PRESERVED_REGS` is `128`, matching GCC's pseudo-register space comment.
- `dwarf_to_unw_regnum(reg)` accepts only registers below `16`.
- `dwarf_is_big_endian(addr_space)` is fixed to `0`.
- `dwarf_to_cursor(c)` performs the standard cast.
- `dwarf_loc_t` stores `.val` and, outside `UNW_LOCAL_ONLY`, `.type`.

## Control Flow
No runtime flow. The macros control how generic DWARF code interprets ARM unwind metadata.

## Dependencies
- Relies on core libunwind typedefs and ARM register numbering conventions.

## Integration Points
- Selected by `include/tdep/dwarf-config.h` on `__arm__`.
- Used together with `tdep-arm/libunwind_i.h` and ARM EHABI/DWARF parsing helpers.

## Risks
- Unknown DWARF register numbers collapse to `0`, which can hide malformed unwind data.
- Endianness is assumed little-endian even though some ARM environments can differ.

## Test/Build Signals
- Build signal: DWARF parsing code compiles for ARM.
- Runtime signal: preserved core register recovery from ARM DWARF unwind info is correct.
