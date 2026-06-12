# Research: sources/libunwind/include/tdep-riscv/dwarf-config.h

## Purpose
Defines RISC-V DWARF register-space sizing and location typing for libunwind.

## Important APIs/Data Structures
- `DWARF_NUM_PRESERVED_REGS` is `66`, covering integer, floating-point, and pseudo-registers.
- `DWARF_REGNUM_MAP_LENGTH` aliases the preserved-register count.
- `dwarf_is_big_endian(addr_space)` is fixed to `0`.
- `dwarf_to_cursor(c)` is the standard cast.
- `dwarf_loc_t` always includes both `.val` and `.type`.

## Control Flow
No runtime behavior; the macros configure generic DWARF code.

## Dependencies
- Requires libunwind base types and RISC-V register conventions.

## Integration Points
- Selected by `tdep/dwarf-config.h` for RISC-V targets.
- Consumed by `tdep-riscv/libunwind_i.h`.

## Risks
- Assumes little-endian only.
- The always-present type field means local and remote code must agree on the same `dwarf_loc_t` shape.

## Test/Build Signals
- Build signal: RISC-V DWARF parsing compiles cleanly.
- Runtime signal: integer and floating-point preserved-register interpretation matches emitted unwind info.
