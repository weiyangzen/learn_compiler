# Research: sources/libunwind/src/ppc64/Gapply_reg_state.c

## Purpose
Exposes the PPC64 backend entry point for applying a saved DWARF register-state program to a live unwind cursor. It is a small adapter from the public cursor type to the shared DWARF engine.

## Important APIs/Data Structures
Main API is `unw_apply_reg_state(unw_cursor_t *cursor, void *reg_states_data)`. Important structure is `struct cursor`, especially its embedded `dwarf` state; `reg_states_data` is treated as `dwarf_reg_state_t *`.

## Control Flow
Straight cast-and-forward path: convert the cursor to `struct cursor *`, cast the opaque state blob, and return `dwarf_apply_reg_state(&c->dwarf, ...)`. There is no PPC64-specific branching.

## Dependencies
Depends on `unwind_i.h` and the common DWARF layer reached through the cursor.

## Integration Points
Connects the public PPC64 API surface to generic DWARF state replay used by higher-level unwind-state iteration and restore flows.

## Risks
Risk is mostly type coupling: the function assumes the cursor and state blob are valid for the PPC64/DWARF backend.

## Test/Build Signals
Build signal is minimal but clear: compilation proves the expected symbol exists; runtime validation comes from DWARF state replay tests on PPC64 frames.
