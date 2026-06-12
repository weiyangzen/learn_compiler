# Research: sources/libunwind/include/tdep-x86/dwarf-config.h

## Purpose
Defines x86 DWARF preserved-register sizing, register-map length, and location typing for libunwind.

## Important APIs/Data Structures
- `DWARF_NUM_PRESERVED_REGS` is `17`.
- `DWARF_REGNUM_MAP_LENGTH` is `19`.
- `dwarf_is_big_endian(addr_space)` is fixed to `0`.
- `dwarf_to_cursor(c)` performs the standard cast.
- `dwarf_loc_t` stores both `.val` and `.type`.

## Control Flow
No runtime behavior.

## Dependencies
- Depends on x86 register numbering and core libunwind types.

## Integration Points
- Selected by `tdep/dwarf-config.h` for `__i386__`.
- Used together with `tdep-x86/libunwind_i.h`.

## Risks
- Register-map length exceeding preserved-register count implies remapping complexity that must stay consistent with implementation code.

## Test/Build Signals
- Build signal: x86 DWARF code compiles.
- Runtime signal: CFA and register recovery from DWARF unwind info matches GCC's x86 register model.
