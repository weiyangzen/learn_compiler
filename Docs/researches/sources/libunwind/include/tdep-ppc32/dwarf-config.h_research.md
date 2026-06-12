# Research: sources/libunwind/include/tdep-ppc32/dwarf-config.h

## Purpose
Defines PPC32 DWARF preserved-register sizing and location typing used by libunwind.

## Important APIs/Data Structures
- `DWARF_NUM_PRESERVED_REGS` and `DWARF_REGNUM_MAP_LENGTH` are both `115`.
- `dwarf_is_big_endian(addr_space)` is fixed to `1`.
- `dwarf_to_cursor(c)` provides the standard cast.
- `dwarf_loc_t` stores a value and optional type metadata.

## Control Flow
There is no runtime logic; it statically configures generic DWARF handling.

## Dependencies
- Depends on libunwind core typedefs and PPC register numbering assumptions.

## Integration Points
- Included through `tdep/dwarf-config.h` for 32-bit PowerPC.
- Used by `tdep-ppc32/libunwind_i.h`.

## Risks
- The comment still says "For PPC64", showing shared lineage and some maintenance ambiguity.
- Endianness is hard-coded big-endian, which may not cover all PPC32 deployment variants.

## Test/Build Signals
- Build signal: PPC32 generic DWARF code compiles.
- Runtime signal: preserved integer, FP, and vector register handling aligns with emitted unwind info.
