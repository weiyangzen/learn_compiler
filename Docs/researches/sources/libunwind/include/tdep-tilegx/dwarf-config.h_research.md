# Research: sources/libunwind/include/tdep-tilegx/dwarf-config.h

## Purpose
Defines TileGX-specific DWARF preserved-register count, register-map length, and location typing.

## Important APIs/Data Structures
- `DWARF_NUM_PRESERVED_REGS` is `188`.
- `DWARF_REGNUM_MAP_LENGTH` is `(56 + 2)`, showing only a subset is directly mapped despite the larger preserved-register space.
- `dwarf_is_big_endian(addr_space)` depends on `addr_space->big_endian`.
- `dwarf_to_cursor(c)` and `dwarf_loc_t` follow the standard pattern.

## Control Flow
No runtime behavior; the header configures generic DWARF code.

## Dependencies
- Requires libunwind core types and a TileGX address-space struct with `big_endian`.

## Integration Points
- Selected by `tdep/dwarf-config.h` for `__tilegx__`.
- Used with `tdep-tilegx/libunwind_i.h`.

## Risks
- The difference between preserved-register count and map length suggests nontrivial register mapping expectations that must be respected elsewhere.

## Test/Build Signals
- Build signal: TileGX DWARF code compiles.
- Runtime signal: direct-mapped registers and preserved-state interpretation agree with emitted unwind metadata.
