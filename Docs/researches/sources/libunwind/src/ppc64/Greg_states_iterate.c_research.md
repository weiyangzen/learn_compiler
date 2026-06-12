# Research: sources/libunwind/src/ppc64/Greg_states_iterate.c

## Purpose
Exposes the PPC64 entry point for iterating DWARF register-state snapshots associated with a cursor. It is a thin adapter to the shared DWARF iterator.

## Important APIs/Data Structures
Main API is `unw_reg_states_iterate(unw_cursor_t *cursor, unw_reg_states_callback cb, void *token)`. Important structure is the embedded DWARF cursor inside `struct cursor`.

## Control Flow
It casts the public cursor to `struct cursor *` and returns `dwarf_reg_states_iterate(&c->dwarf, cb, token)`. There is no PPC64-specific branching.

## Dependencies
Depends on `unwind_i.h` and the shared DWARF iterator implementation.

## Integration Points
Connects the PPC64 public API to the generic DWARF state iterator used by higher-level tooling.

## Risks
Risk is mostly valid-type assumptions for the cursor and callback/token contract.

## Test/Build Signals
Build signal is presence of the expected symbol; runtime signal is successful state iteration on PPC64 unwind info.
