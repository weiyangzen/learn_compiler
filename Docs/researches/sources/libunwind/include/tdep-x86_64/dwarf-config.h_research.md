# Research: sources/libunwind/include/tdep-x86_64/dwarf-config.h

## Purpose
Defines x86_64 DWARF preserved-register count and location typing, with an optional larger register space for MS ABI support.

## Important APIs/Data Structures
- `DWARF_NUM_PRESERVED_REGS` is `17` normally or `33` when `CONFIG_MSABI_SUPPORT` is enabled.
- `DWARF_REGNUM_MAP_LENGTH` mirrors the chosen preserved-register count.
- `dwarf_is_big_endian(addr_space)` is fixed to `0`.
- `dwarf_to_cursor(c)` performs the standard cast.
- `dwarf_loc_t` stores `.val` and `.type`.

## Control Flow
Compile-time control flow expands the preserved-register count when MS ABI support is configured.

## Dependencies
- Depends on the `CONFIG_MSABI_SUPPORT` build configuration and libunwind core types.

## Integration Points
- Selected by `tdep/dwarf-config.h` for `__x86_64__` or `__amd64__`.
- Used by `tdep-x86_64/libunwind_i.h`.

## Risks
- The comment says the base value still needs verification, so register-count assumptions should be treated carefully.
- MS ABI support changes the visible register space and must stay aligned with the rest of the x86_64 target code.

## Test/Build Signals
- Build signal: x86_64 builds compile in both normal and MS ABI configurations.
- Runtime signal: DWARF register mapping covers the expected preserved registers for the active ABI mode.
