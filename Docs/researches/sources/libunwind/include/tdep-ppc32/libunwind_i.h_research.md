# Research: sources/libunwind/include/tdep-ppc32/libunwind_i.h

## Purpose
Implements the 32-bit PowerPC internal target layer for libunwind, including vector-register location support, signal-frame tracking, and target hook dispatch.

## Important APIs/Data Structures
- `unw_tdep_frame_t` is empty.
- `struct unw_addr_space` stores accessors, cache-generation state, debug-frame lists, and a `validate` flag.
- `struct cursor` embeds `dwarf_cursor` and tracks whether a Linux RT signal frame was encountered plus its address.
- Location typing includes `DWARF_LOC_TYPE_FP`, `DWARF_LOC_TYPE_REG`, and `DWARF_LOC_TYPE_V` for vector state.
- Inline helpers `dwarf_getvr`/`dwarf_putvr` handle vector register access; `dwarf_getfp`/`dwarf_putfp` and `dwarf_get`/`dwarf_put` cover FP and integer state.
- `tdep_get_func_addr` is an extra PPC hook not present on all targets.
- `tdep_*` macros bind init, proc-info lookup, unwind search, ELF helpers, and accessor hooks.

## Control Flow
- Local mode treats locations as direct addresses from `tdep_uc_addr`.
- Remote mode dispatches through `access_reg`, `access_fpreg`, and `access_mem`.
- Vector and FP helpers assert against mismatched location types before reading memory or registers.
- Proc-info lookup uses either generic DWARF helpers or address-space callbacks depending on `UNW_LOCAL_ONLY`.

## Dependencies
- Includes `<libunwind.h>`, `<stdatomic.h>`, `elf32.h`, `mempool.h`, and `dwarf.h`.
- Depends on vector-aware FP accessor semantics in the rest of libunwind.

## Integration Points
- Allows generic DWARF unwinding to manipulate PowerPC integer, FP, and vector-preserved state uniformly.
- Signal handling currently names only POSIX `ucontext_t` RT frames.

## Risks
- Big-endian is hard-coded through `tdep_big_endian(as) 1`.
- Vector-register support increases complexity and must stay aligned with the FP accessor contract.
- Signal support appears narrower than on some other architectures.

## Test/Build Signals
- Build signal: PPC32 objects compile with vector-register helper support.
- Runtime signal: unwinding restores integer, FP, and vector preserved registers across normal and Linux RT signal frames.
