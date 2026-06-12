# Research: sources/libunwind/include/tdep-hppa/libunwind_i.h

## Purpose
Provides HPPA's internal libunwind target layer: address-space state, cursor shape, and DWARF access helpers for both local and remote unwinding.

## Important APIs/Data Structures
- `unw_tdep_frame_t` is empty, indicating no HPPA-specific fast-trace frame cache.
- `struct unw_addr_space` stores accessors, atomic cache generation, dynamic cache fields, and debug-frame tracking.
- `struct cursor` embeds `dwarf_cursor` and tracks whether a Linux RT signal frame has been encountered plus its address.
- Local and remote `dwarf_getfp`, `dwarf_putfp`, `dwarf_get`, and `dwarf_put` helpers perform direct or accessor-based state access.
- `tdep_*` macros bind generic code to HPPA-specific init, unwind-table search, proc-info lookup, and register access hooks.

## Control Flow
- Generic DWARF logic uses the inline access helpers to fetch register and memory contents.
- Signal-frame handling is a simple enum with `HPPA_SCF_NONE` and `HPPA_SCF_LINUX_RT_SIGFRAME`.
- Remote builds dispatch proc-info and state access through `unw_accessors`; local builds call generic DWARF helpers directly.

## Dependencies
- Includes `<libunwind.h>`, `<stdatomic.h>`, `elf32.h`, `mempool.h`, and `dwarf.h`.

## Integration Points
- Shares cache and proc-info infrastructure with libunwind's generic layers.
- Uses `UNW_ARCH_OBJ(uc_addr)` to map a `ucontext_t` register number to storage in local unwinding.

## Risks
- Signal support appears narrow, covering only POSIX `ucontext_t` RT frames.
- The file assumes big-endian operation via `tdep_big_endian(as) 1`.
- There is no HPPA-specific fast-trace support, so performance optimizations available on other targets are absent.

## Test/Build Signals
- Build signal: HPPA local and remote unwind objects compile.
- Runtime signal: stack walks through standard frames and Linux RT signal frames recover correct register state.
