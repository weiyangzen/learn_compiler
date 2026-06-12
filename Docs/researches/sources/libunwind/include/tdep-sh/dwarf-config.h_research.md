# Research: sources/libunwind/include/tdep-sh/dwarf-config.h

## Purpose
Defines SuperH-specific DWARF preserved-register count, endianness behavior, and register mapping for libunwind.

## Important APIs/Data Structures
- `DWARF_NUM_PRESERVED_REGS` is `18`.
- `dwarf_to_unw_regnum(reg)` accepts registers through `UNW_SH_PR`.
- `dwarf_is_big_endian(addr_space)` depends on `addr_space->big_endian`.
- `dwarf_to_cursor(c)` and `dwarf_loc_t` follow the standard libunwind pattern.

## Control Flow
No runtime logic; the file configures generic DWARF behavior.

## Dependencies
- Requires SuperH register constants and libunwind base typedefs.

## Integration Points
- Selected by `tdep/dwarf-config.h` for `__sh__`.
- Used with `tdep-sh/libunwind_i.h`.

## Risks
- Unexpected DWARF register numbers map to `0`.
- Endianness relies on address-space initialization.

## Test/Build Signals
- Build signal: SH DWARF code compiles.
- Runtime signal: SH preserved-register recovery from DWARF unwind info works in both endian modes if supported.
