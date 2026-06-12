# Research: sources/libunwind/src/arm/Gglobal.c

## Purpose
This file owns one-time global initialization for the ARM target-dependent libunwind layer.

## Important APIs/Data Structures
- `tdep_init()` is the initialization entry point defined here.
- `define_lock(...)` and the `atomic_bool` guard serialize first-time setup.
- `unwi_full_mask` and the local address-space initializer are part of the state established during initialization.

## Control Flow
Initialization fills the full signal mask, acquires the architecture lock, checks the atomic done flag, runs the target-specific local address-space setup once, marks initialization complete, and releases the lock.

## Dependencies
- Depends on `unwind_i.h` for locks, masks, and local init hooks.
- Depends on `dwarf_i.h` because the target layer is attached to shared DWARF infrastructure.
- Direct includes in the file: `"unwind_i.h"`, `"dwarf_i.h"`.
- Locally defined functions or helpers include: `tdep_init`.

## Integration Points
- `Ginit_local.c`, `Ginit_remote.c`, and tracing paths depend on `tdep_init()` having run before they touch shared arch-global state.
- The file belongs to the ARM source sets that `src/CMakeLists.txt` and `src/Makefile.am` enumerate for both the common `libunwind.la` build and the arch-specific `libunwind-arm.la` variant, with OS-specific selection in `Makefile.am` for `Gos-*` and `Los-*` files.

## Risks
- Incorrect one-time initialization is a process-wide bug, so small ordering mistakes here can destabilize every unwind operation.
- The done flag and lock protocol must stay consistent with any future changes to signal-mask or cache initialization.
- The listed source is 70 lines long, so review effort should be scaled to a relatively small implementation surface.

## Test/Build Signals
The file belongs to the ARM source sets that `src/CMakeLists.txt` and `src/Makefile.am` enumerate for both the common `libunwind.la` build and the arch-specific `libunwind-arm.la` variant, with OS-specific selection in `Makefile.am` for `Gos-*` and `Los-*` files. There are no file-local tests; failures usually appear as first-use crashes or inconsistent behavior across threads.
