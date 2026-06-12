# Research: sources/libunwind/include/tdep-ppc64/libunwind_i.h

## Purpose
Defines libunwind's PPC64 target-dependent internal layer, including ABI/endian-aware address-space state, vector-register support, and signal-frame bookkeeping.

## Important APIs/Data Structures
- `unw_tdep_frame_t` is empty.
- `struct unw_addr_space` stores accessors, `big_endian`, `ppc64_abi_t abi`, cache-generation state, debug-frame tracking, and `validate`.
- `struct cursor` embeds `dwarf_cursor` plus signal-context classification and saved signal frame address.
- Location typing includes integer, FP, and vector variants.
- Inline helpers `dwarf_getvr`/`dwarf_putvr`, `dwarf_getfp`/`dwarf_putfp`, and `dwarf_get`/`dwarf_put` perform local or accessor-based access.
- `tdep_get_func_addr` supplements the usual target hook set.
- `tdep_*` macros bind generic logic to PPC64-specific init, proc-info lookup, and accessors.

## Control Flow
- Local mode dereferences register locations directly from `tdep_uc_addr`.
- Remote mode routes through accessor callbacks and distinguishes register versus memory locations using the `.type` field.
- Signal handling distinguishes ordinary frames from Linux RT `ucontext_t` frames.
- Proc-info lookup switches between local DWARF helper calls and address-space callback dispatch.

## Dependencies
- Includes `<libunwind.h>`, `<stdatomic.h>`, `elf64.h`, `mempool.h`, and `dwarf.h`.
- Depends on `ppc64_abi_t` and the surrounding libunwind register-access infrastructure.

## Integration Points
- Serves as the PPC64 bridge between generic DWARF unwinding and ABI-aware register/memory access.
- Endianness flows from the address-space object into both DWARF config and runtime helpers.

## Risks
- Vector-register support widens the surface for accessor mismatches.
- Signal support is narrowly enumerated.
- Historical copy-forward comments suggest some implementation debt from early PPC64 bring-up.

## Test/Build Signals
- Build signal: PPC64 code compiles with ABI, FP, and vector handling enabled.
- Runtime signal: unwinding across normal and Linux RT signal frames restores integer, FP, and vector preserved state correctly for both endian modes where supported.
