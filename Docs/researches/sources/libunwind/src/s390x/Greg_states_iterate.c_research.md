# Research: sources/libunwind/src/s390x/Greg_states_iterate.c

## Purpose
Exposes the S390X entry point for iterating DWARF register-state snapshots associated with a cursor. It is a minimal adapter to the generic DWARF iterator.

## Important APIs/Data Structures
Main API is `unw_reg_states_iterate(unw_cursor_t *cursor, unw_reg_states_callback cb, void *token)`. Important structure is the embedded DWARF state in `struct cursor`.

## Control Flow
Casts the cursor and forwards directly to `dwarf_reg_states_iterate(&c->dwarf, cb, token)`.

## Dependencies
Depends on `unwind_i.h` and the shared DWARF iterator.

## Integration Points
Connects the public S390X API to generic unwind-state iteration logic.

## Risks
Risk is limited to valid cursor/callback contract assumptions.

## Test/Build Signals
Build signal is presence of the symbol; runtime signal is correct state iteration on S390X unwind info.
