# Research: sources/libunwind/include/tdep-sh/libunwind_i.h

## Purpose
Provides the SuperH internal target layer for libunwind, including address-space state, signal-frame tracking, and DWARF location access helpers.

## Important APIs/Data Structures
- `unw_tdep_frame_t` is empty.
- `struct unw_addr_space` includes accessors, `big_endian`, cache-generation state, dynamic cache state, and debug-frame tracking.
- `struct cursor` embeds `dwarf_cursor` and tracks Linux signal or RT signal frame addresses plus saved SP/IP.
- Inline local and remote `dwarf_getfp`, `dwarf_putfp`, `dwarf_get`, and `dwarf_put` helpers implement state access.
- `tdep_*` macros bind generic code to SH-specific init, proc-info lookup, ELF helpers, and register accessors.

## Control Flow
- Signal handling distinguishes normal frames from Linux signal and RT signal frames.
- Local mode uses `tdep_uc_addr`-derived direct pointers; remote mode dispatches via accessors.
- Endianness-dependent behavior is delegated to the address-space object.

## Dependencies
- Includes `<libunwind.h>`, `<stdatomic.h>`, `elf32.h`, `mempool.h`, and `dwarf.h`.

## Integration Points
- Connects generic DWARF cursor logic with SH `ucontext` and remote-memory access.
- Participates in the generic dynamic cache and debug-frame mechanisms.

## Risks
- There is no SH-specific fast-trace cache.
- Signal handling is Linux-specific and relatively compact.
- Integer and FP memory access helpers assume a fixed 32-bit chunking model.

## Test/Build Signals
- Build signal: SH local and remote unwinding code compiles.
- Runtime signal: unwinding succeeds through standard, signal, and RT signal frames with correct SP/IP recovery.
