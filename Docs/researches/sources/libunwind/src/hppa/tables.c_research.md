# Research: sources/libunwind/src/hppa/tables.c

## Purpose
- This file is the HPPA table-search backend stub for libunwind. It is meant to supply procedure lookup and unwind-table search hooks for the architecture-specific address space.
- In its current state it mostly documents the expected hook surface rather than providing a working HPPA unwinder implementation.

## Important APIs/Data Structures
- The key entry points are `tdep_find_proc_info()`, `tdep_search_unwind_table()`, and `tdep_put_unwind_info()`.
- The only local helper is `is_local_addr_space()`, which distinguishes the local HPPA address-space singleton from remote address spaces so cleanup behavior can differ.

## Control Flow
- `tdep_find_proc_info()` and `tdep_search_unwind_table()` are placeholder implementations that print diagnostic text and return success-like values without building real unwind metadata.
- `tdep_put_unwind_info()` performs the only meaningful control flow: it ignores null `pi->unwind_info`, and otherwise frees unwind data only for non-local address spaces.

## Dependencies
- The file depends on `unwind_i.h` for HPPA symbol aliases, `unw_addr_space_t`, `unw_proc_info_t`, and hidden-symbol annotations.
- Its cleanup path also assumes the generic libunwind convention that remotely materialized unwind information may need heap ownership transfer and explicit `free()`.

## Integration Points
- These hooks are wired into the HPPA address-space accessor table via architecture initialization code elsewhere in the libunwind port.
- Any real HPPA unwinding support must eventually route procedure discovery and table parsing through these functions, so they are integration choke points even though they are mostly unimplemented.

## Risks
- The two lookup functions currently do not perform real work, so any caller expecting HPPA unwind coverage would receive misleadingly incomplete behavior instead of an architecture-quality implementation.
- The placeholder `printf()` diagnostics make this file unsuitable for signal-safe or production unwind paths until the stubs are replaced.

## Test/Build Signals
- The clearest build signal is simply that the file compiles and exports the expected HPPA hook names.
- There are no functional tests or real success paths here; runtime use would quickly reveal the port is incomplete because procedure lookup never constructs real unwind state.
