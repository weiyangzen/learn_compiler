# Research: sources/libunwind/include/tdep-mips/dwarf-config.h

## Purpose
Defines MIPS-specific DWARF preserved-register capacity, endianness, and register-number mapping.

## Important APIs/Data Structures
- `DWARF_NUM_PRESERVED_REGS` is `188`.
- `dwarf_to_unw_regnum(reg)` maps only the first 32 DWARF registers directly.
- `dwarf_is_big_endian(addr_space)` depends on `addr_space->big_endian`.
- `dwarf_to_cursor(c)` casts to `unw_cursor_t`.
- `dwarf_loc_t` stores `.val` and, in non-local builds, `.type`.

## Control Flow
The header supplies macro-time configuration only.

## Dependencies
- Requires `big_endian` to exist on the target address-space structure.
- Depends on MIPS register-number conventions from the broader libunwind headers.

## Integration Points
- Chosen by the generic `tdep/dwarf-config.h` router on `__mips__`.
- Consumed by `tdep-mips/libunwind_i.h`.

## Risks
- Unknown DWARF registers map to `0`.
- Endianness correctness depends on the address space being initialized accurately.

## Test/Build Signals
- Build signal: MIPS DWARF code compiles with the expected macros.
- Runtime signal: big-endian and little-endian MIPS unwind info both decode correctly when the address space is configured properly.
