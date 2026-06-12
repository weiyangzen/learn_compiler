# Research: sources/libunwind/src/hppa/Gapply_reg_state.c

## Purpose
Exposes the HPPA public API for applying a precomputed DWARF register-state blob to a cursor.

## Important APIs/Data Structures
Exports `unw_apply_reg_state(unw_cursor_t *cursor, void *reg_states_data)`. It casts the public cursor to `struct cursor` and forwards to `dwarf_apply_reg_state()` with a `dwarf_reg_state_t`.

## Control Flow
There is no HPPA-specific state-machine logic here; the function is a thin wrapper over the generic DWARF implementation.

## Dependencies
Depends on `unwind_i.h` and the DWARF backend surfaced through that header.

## Integration Points
This is the target-facing hook paired with `unw_reg_states_iterate()`, letting clients capture register states and reapply them to an HPPA cursor.

## Risks
Type compatibility between the public opaque data blob and `dwarf_reg_state_t` is assumed. Any mismatch in producer/consumer expectations would surface here.

## Test/Build Signals
Validation should combine `unw_reg_states_iterate()` with `unw_apply_reg_state()` on HPPA cursors and confirm the cursor transitions match ordinary stepping.
