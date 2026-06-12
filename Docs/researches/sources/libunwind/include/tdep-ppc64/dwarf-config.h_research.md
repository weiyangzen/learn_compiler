# Research: sources/libunwind/include/tdep-ppc64/dwarf-config.h

## Purpose
Defines PPC64-specific DWARF preserved-register count, register-map length, and endianness handling.

## Important APIs/Data Structures
- `DWARF_NUM_PRESERVED_REGS` and `DWARF_REGNUM_MAP_LENGTH` are `115`.
- `dwarf_is_big_endian(addr_space)` reads `addr_space->big_endian`.
- `dwarf_to_cursor(c)` casts to `unw_cursor_t`.
- `dwarf_loc_t` stores a value and type metadata.

## Control Flow
No runtime logic beyond macro expansion.

## Dependencies
- Requires the PPC64 `unw_addr_space` structure to expose `big_endian`.

## Integration Points
- Selected by `tdep/dwarf-config.h` for `__powerpc64__`.
- Used by `tdep-ppc64/libunwind_i.h`.

## Risks
- Comments note the file was adapted from x86_64 to bootstrap support, so historical copy-forward debt remains.
- Correctness depends on `big_endian` being initialized to match the active PPC64 ABI.

## Test/Build Signals
- Build signal: PPC64 DWARF code compiles.
- Runtime signal: big-endian versus little-endian PPC64 unwind parsing behaves according to address-space configuration.
