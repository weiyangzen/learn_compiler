# Research: sources/libunwind/src/arm/Gapply_reg_state.c

## Purpose
This file exposes `files` for ARM and acts as a thin bridge from libunwind cursors to the shared DWARF register-state application logic.

## Important APIs/Data Structures
- `unw_apply_reg_state(unw_cursor_t *, void *)` is the public entry point in this file.
- `struct cursor` is recovered from the opaque cursor handle.
- `dwarf_apply_reg_state()` consumes the `dwarf_reg_state_t` blob and mutates the cursor state.

## Control Flow
The function casts the opaque cursor, forwards the embedded `c->dwarf` state plus the supplied register-state block to `dwarf_apply_reg_state()`, and returns that helper result unchanged.

## Dependencies
- Depends on `unwind_i.h` for `struct cursor` and DWARF cursor embedding.
- Depends on the shared DWARF backend for the real state-application work.
- Direct includes in the file: `"unwind_i.h"`.
- Locally defined functions or helpers include: `files`.

## Integration Points
- Pairs with `Greg_states_iterate.c`, which produces compatible register-state callbacks over the same DWARF cursor.
- The file belongs to the ARM source sets that `src/CMakeLists.txt` and `src/Makefile.am` enumerate for both the common `libunwind.la` build and the arch-specific `libunwind-arm.la` variant, with OS-specific selection in `Makefile.am` for `Gos-*` and `Los-*` files.

## Risks
- The file has no validation layer of its own, so type or layout mismatches in the supplied state blob will surface only in the DWARF backend.
- Because it is a straight-through adapter, any ABI change in `struct cursor` or `dwarf_reg_state_t` must stay synchronized across the architecture port.
- The listed source is 37 lines long, so review effort should be scaled to a relatively small implementation surface.

## Test/Build Signals
The file belongs to the ARM source sets that `src/CMakeLists.txt` and `src/Makefile.am` enumerate for both the common `libunwind.la` build and the arch-specific `libunwind-arm.la` variant, with OS-specific selection in `Makefile.am` for `Gos-*` and `Los-*` files. The file is small and usually covered indirectly by unwinding/reg-state API tests rather than dedicated unit tests.
