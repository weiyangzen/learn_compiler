# Research: sources/libunwind/include/tdep-hppa/dwarf-config.h

## Purpose
Defines HPPA-specific DWARF configuration, especially preserved-register count and endianness, for libunwind's generic DWARF machinery.

## Important APIs/Data Structures
- `DWARF_NUM_PRESERVED_REGS` is `89`, aligned with the GCC comment.
- `dwarf_to_unw_regnum(reg)` accepts any register below the preserved-register limit.
- `dwarf_is_big_endian(addr_space)` is hard-coded to `1`.
- `dwarf_to_cursor(c)` casts to `unw_cursor_t`.
- `dwarf_loc_t` holds a value and optional type.

## Control Flow
No runtime control flow is defined; the header configures generic register-location interpretation.

## Dependencies
- Relies on libunwind base typedefs and HPPA register numbering assumptions.

## Integration Points
- Chosen by the generic `tdep/dwarf-config.h` dispatcher on `__hppa__`.
- Used by HPPA-specific internal unwind code.

## Risks
- The type comment references `X86_LOC_TYPE_*`, which suggests copy-paste lineage and increases maintenance risk.
- Endianness is fixed to big-endian; alternate ABI variants would need changes.

## Test/Build Signals
- Build signal: HPPA DWARF code compiles with the expected macros.
- Runtime signal: preserved register decoding from HPPA DWARF unwind info matches actual frame layouts.
