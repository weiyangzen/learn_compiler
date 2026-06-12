# Research: sources/libunwind/src/riscv/Gget_proc_info.c

## Purpose
Returns procedure-info metadata for a RISC-V cursor, preferring DWARF data but synthesizing a minimal range when metadata is missing.

## Important APIs/Data Structures
Main API is `unw_get_proc_info(unw_cursor_t *cursor, unw_proc_info_t *pi)`. Important state is `c->dwarf.pi` and the current `c->dwarf.ip`.

## Control Flow
Calls `dwarf_make_proc_info(&c->dwarf)`. On success it copies `c->dwarf.pi`. On failure it zeroes `*pi` and synthesizes a minimal range `[ip, ip+1)`.

## Dependencies
Depends on `unwind_i.h` and the common DWARF procedure-info helper.

## Integration Points
Bridges generic proc-info queries and the RISC-V backend, allowing callers to proceed even when unwind metadata is sparse.

## Risks
Risk is that the fallback range is intentionally coarse and not a true function extent.

## Test/Build Signals
Runtime signal is that metadata-rich and metadata-poor frames both return usable `unw_proc_info_t` objects.
