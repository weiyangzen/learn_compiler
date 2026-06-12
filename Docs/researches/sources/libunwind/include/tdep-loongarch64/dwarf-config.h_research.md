# Research: sources/libunwind/include/tdep-loongarch64/dwarf-config.h

## Purpose
Defines LoongArch64-specific DWARF preserved-register counts and register mapping rules for libunwind.

## Important APIs/Data Structures
- `DWARF_NUM_PRESERVED_REGS` is `74`, covering integer, floating-point, condition-code, and pseudo-register counts described in the comment.
- `dwarf_to_unw_regnum(reg)` accepts only the first 32 registers.
- `dwarf_is_big_endian(addr_space)` is fixed to `0`.
- `dwarf_to_cursor(c)` performs the standard cast.
- `dwarf_loc_t` stores a location value and optional type field.

## Control Flow
No runtime control flow; the macros parameterize generic DWARF parsing.

## Dependencies
- Requires libunwind base types and LoongArch register numbering conventions.

## Integration Points
- Selected by `include/tdep/dwarf-config.h` for `__loongarch64`.
- Works with `tdep-loongarch64/libunwind_i.h`.

## Risks
- Only the first 32 DWARF registers map directly, so unexpected register encodings fall back to `0`.
- Endianness is assumed little-endian only.

## Test/Build Signals
- Build signal: LoongArch64 DWARF parsing compiles.
- Runtime signal: preserved register and CFA interpretation matches emitted LoongArch64 unwind info.
