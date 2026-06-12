# Research: sources/libunwind/src/hppa/Greg_states_iterate.c

## Purpose
Exposes iteration over DWARF register-state transitions for HPPA cursors.

## Important APIs/Data Structures
Exports `unw_reg_states_iterate(unw_cursor_t *cursor, unw_reg_states_callback cb, void *token)`.

## Control Flow
It simply casts the public cursor to `struct cursor` and forwards the request to `dwarf_reg_states_iterate(&c->dwarf, cb, token)`.

## Dependencies
Depends on `unwind_i.h` and the generic DWARF parser backend.

## Integration Points
Pairs with `Gapply_reg_state.c` to let clients enumerate and later apply the register-state intervals described by an FDE.

## Risks
Minimal local risk; correctness is inherited from `Gparser.c`.

## Test/Build Signals
Validation should ensure callbacks are invoked over expected IP ranges on HPPA frames with usable DWARF unwind info.
