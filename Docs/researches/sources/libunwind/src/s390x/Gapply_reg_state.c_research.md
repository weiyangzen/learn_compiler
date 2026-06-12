# Research: sources/libunwind/src/s390x/Gapply_reg_state.c

## Purpose
Exposes the S390X backend entry point for applying a saved DWARF register-state program to a live cursor. It is a thin adapter to the shared DWARF engine.

## Important APIs/Data Structures
Main API is `unw_apply_reg_state(unw_cursor_t *cursor, void *reg_states_data)`. Important structure is `struct cursor` and its embedded DWARF state.

## Control Flow
Casts the public cursor and forwards directly to `dwarf_apply_reg_state(&c->dwarf, ...)` with no S390X-specific branching.

## Dependencies
Depends on `unwind_i.h` and the common DWARF helper layer.

## Integration Points
Connects the public S390X API surface to generic DWARF register-state replay.

## Risks
Risk is mostly type coupling for the cursor and opaque state blob.

## Test/Build Signals
Build signal is presence of the symbol; runtime signal is successful DWARF register-state replay on S390X frames.
