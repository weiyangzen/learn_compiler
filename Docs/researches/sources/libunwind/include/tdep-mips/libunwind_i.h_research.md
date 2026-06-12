# Research: sources/libunwind/include/tdep-mips/libunwind_i.h

## Purpose
Implements the MIPS target-dependent internal layer for libunwind, including ABI-aware memory access, endianness-sensitive helpers, and address-size selection.

## Important APIs/Data Structures
- `unw_tdep_frame_t` is empty, so no MIPS-specific fast-trace frame cache is modeled here.
- `struct unw_addr_space` includes accessors, `big_endian`, `mips_abi_t abi`, `addr_size`, cache-generation state, and debug-frame support.
- `struct cursor` extends `dwarf_cursor` with a `sigcontext_addr`.
- For local builds, `mips_reg_t` adjusts to `_ABIN32` versus other ABIs.
- Helper functions `read_s32` and `write_s32` perform endian-aware 32-bit subword memory access in remote mode.
- Inline `dwarf_getfp`, `dwarf_putfp`, `dwarf_get`, and `dwarf_put` handle local and remote register or memory access.
- `tdep_*` macros wire generic code to MIPS init, unwind-table search, ELF helpers, and register accessors.

## Control Flow
- Include-time logic selects `elf64.h` for local 64-bit ABI builds, otherwise `elf32.h`.
- Remote `dwarf_get` and `dwarf_put` branch by ABI: O32 uses `read_s32`/`write_s32`, N32 reads halfwords depending on endianness, and other ABIs use full-word memory access.
- Local mode treats DWARF locations as direct register-memory pointers derived from `tdep_uc_addr`.

## Dependencies
- Includes `<libunwind.h>`, `<stdatomic.h>`, `mempool.h`, `dwarf.h`, and either `elf32.h` or `elf64.h`.
- Depends on MIPS ABI macros such as `_MIPS_SIM`, `_ABI64`, and `_ABIN32`.

## Integration Points
- Bridges generic DWARF unwinding with MIPS ABI quirks and endian-sensitive memory layout.
- Uses the address-space `abi` and `big_endian` fields to interpret saved register values correctly.

## Risks
- FPU helpers are marked `FIXME`, so floating-point state support is incomplete.
- ABI-conditional word extraction is subtle; mistakes in O32/N32 handling will yield wrong register values.
- Signal-frame handling appears minimal compared with other architectures.

## Test/Build Signals
- Build signal: MIPS code compiles across O32/N32/64-bit configurations.
- Runtime signal: unwinding on both endian variants and across ABI modes returns correct integer-register values from memory-saved frames.
