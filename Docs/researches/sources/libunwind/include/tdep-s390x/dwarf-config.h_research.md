# Research: sources/libunwind/include/tdep-s390x/dwarf-config.h

## Purpose
Defines s390x DWARF preserved-register sizing, register-map length, and location typing for libunwind.

## Important APIs/Data Structures
- `DWARF_NUM_PRESERVED_REGS` and `DWARF_REGNUM_MAP_LENGTH` are `66`.
- `dwarf_is_big_endian(addr_space)` is fixed to `1`.
- `dwarf_to_cursor(c)` performs the standard cast.
- `dwarf_loc_t` always stores `.val` and `.type`.

## Control Flow
There is no runtime logic; it parameterizes generic DWARF parsing.

## Dependencies
- Requires libunwind base types and s390x register-number conventions.

## Integration Points
- Chosen by `tdep/dwarf-config.h` for `__s390x__`.
- Works with the richer location typing in `tdep-s390x/libunwind_i.h`.

## Risks
- Comments still reference x86/x86_64 modification lineage, reflecting maintenance debt.
- Big-endian-only behavior is assumed.

## Test/Build Signals
- Build signal: s390x DWARF code compiles.
- Runtime signal: s390x register and CFA recovery from DWARF data matches the ELF ABI expectations.
