# Research: sources/libunwind/include/tdep-aarch64/dwarf-config.h

## Purpose
Defines AArch64-specific DWARF mapping parameters used by libunwind's generic DWARF cursor code.

## Important APIs/Data Structures
- `DWARF_NUM_PRESERVED_REGS` is set to `97`, matching the GCC register-frame model noted in comments.
- `dwarf_is_big_endian(addr_space)` is hard-coded to `0`.
- `dwarf_to_unw_regnum(reg)` maps DWARF registers through `UNW_AARCH64_V31`, otherwise falling back to `0`.
- `dwarf_to_cursor(c)` casts a `dwarf_cursor` to `unw_cursor_t`.
- `dwarf_loc_t` stores a location value plus an optional `type` field outside `UNW_LOCAL_ONLY`.

## Control Flow
There is no runtime logic beyond macro expansion. The header configures how generic DWARF code interprets register numbers and location objects.

## Dependencies
- Requires `unw_word_t`, `unw_cursor_t`, and AArch64 register constants such as `UNW_AARCH64_V31` from broader libunwind headers.

## Integration Points
- Included through `include/tdep/dwarf-config.h` when building for `__aarch64__`.
- Consumed by `tdep-aarch64/libunwind_i.h` and generic DWARF helper code.

## Risks
- The register-mapping macro silently maps unknown registers to `0`, which can mask unexpected DWARF encodings.
- Endianness is fixed to little-endian, so a big-endian AArch64 variant would need explicit changes.

## Test/Build Signals
- Build signal: generic DWARF code compiles with the AArch64 location type and macros.
- Runtime signal: AArch64 unwind info resolves preserved registers and CFA rules correctly from DWARF metadata.
