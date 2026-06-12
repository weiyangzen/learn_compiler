# Research: sources/libunwind/src/hppa/Gglobal.c

## Purpose
Owns one-time initialization of HPPA target-dependent state, including machine-interface setup, DWARF pools, and the local address space.

## Important APIs/Data Structures
Defines `hppa_lock`, `tdep_init_done`, and exports `tdep_init()`.

## Control Flow
`tdep_init()` fills the full-signal mask, acquires a target-global lock, checks whether another thread already initialized the target, and if not runs `mi_init()`, `dwarf_init()`, and `hppa_local_addr_space_init()`. It then flips `tdep_init_done` and releases the lock.

## Dependencies
Depends on `unwind_i.h`, lock helpers, machine-interface init, and the generic DWARF global initializer.

## Integration Points
Every public HPPA entry path that needs initialized target state checks `tdep_init_done` and calls this function on demand.

## Risks
One-time initialization bugs here affect the entire HPPA backend. Locking and atomic sequencing must remain correct for multi-threaded first use.

## Test/Build Signals
Concurrent first-use tests and repeated initialization from multiple API entry points are the best runtime signals.
