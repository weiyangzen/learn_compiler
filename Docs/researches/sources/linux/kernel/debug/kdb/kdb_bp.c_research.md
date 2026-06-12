# Research: sources/linux/kernel/debug/kdb/kdb_bp.c

## Purpose
This file implements KDB breakpoint and single-step commands. It maintains KDB's breakpoint table, parses software and hardware breakpoint commands, installs/removes breakpoints through KGDB core and architecture hooks, and registers KDB commands such as `bp`, `bph`, `bc`, `be`, `bd`, `bl`, and `ss`.

## Important APIs and Data Structures
- `kdb_breakpoints[KDB_MAXBPT]` is the global KDB breakpoint table.
- `kdb_parsebp()` parses optional hardware breakpoint type and length.
- `_kdb_bp_install()` and `_kdb_bp_remove()` call `dbg_set_sw_break()`, `dbg_remove_sw_break()`, or `arch_kgdb_ops` hardware breakpoint hooks.
- `kdb_bp_install()` installs enabled breakpoints before leaving KDB; `kdb_bp_remove()` removes them on debugger entry.
- `kdb_bp()` handles setting/listing breakpoints; `kdb_bc()` handles clear/enable/disable; `kdb_ss()` handles single-step.
- `kdb_initbptab()` initializes table entries and registers command tables.

## Control Flow
When a user sets `bp`, KDB parses an address, validates it with `kgdb_validate_break_address()`, checks for duplicate addresses, fills a free breakpoint slot, enables it, and prints it. `bph` follows the same path but forces hardware breakpoint parsing. On debugger exit, `kdb_bp_install()` walks enabled slots and installs them. On entry, `kdb_bp_remove()` walks in reverse and removes installed breakpoints. Clear/enable/disable commands operate by breakpoint number, address, or `*`.

Single-step sets KDB state flags. Delayed breakpoint handling avoids immediately reinstalling a breakpoint while stepping over it, marking `bp_delayed` and requesting single-step.

## Dependencies
The file depends on KDB command infrastructure, KDB state flags, address parsing, symbol printing, KGDB software breakpoint helpers, architecture hardware breakpoint operations, register instruction pointer helpers, and `kdb_private.h`.

## Integration Points
`debug_core.c` owns the actual software breakpoint array and architecture breakpoint installation, while KDB owns user-facing breakpoint command state. KDB initialization calls `kdb_initbptab()`. Hardware breakpoint command registration is conditional on `arch_kgdb_ops.flags & KGDB_HW_BREAKPOINT`.

## Risks
Breakpoint state exists in both KDB and KGDB core, so failures during install/remove can desynchronize `bp_installed` and underlying breakpoint slots. Software breakpoints may fail on read-only kernel text, and the command warns users to use `rodata=off` or hardware breakpoints. Duplicate checking is address-only and deliberately cannot represent read and write hardware breakpoints on the same address.

## Test and Build Signals
Build requires `CONFIG_KGDB_KDB`. Runtime validation includes setting/listing/clearing software breakpoints, setting hardware breakpoints when supported, disabling/enabling all breakpoints with `*`, stepping over breakpoints, and verifying breakpoint cleanup on KDB entry and reinstall on exit.
