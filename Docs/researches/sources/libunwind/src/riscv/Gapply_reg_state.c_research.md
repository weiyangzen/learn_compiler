# Research: sources/libunwind/src/riscv/Gapply_reg_state.c

## Purpose
Exposes the RISC-V backend entry point for applying a saved DWARF register-state program to a live cursor. It is a thin adapter to the shared DWARF engine.

## Important APIs/Data Structures
Main API is `unw_apply_reg_state(unw_cursor_t *cursor, void *reg_states_data)`. Important structure is `struct cursor` and its embedded `dwarf` state.

## Control Flow
Straight cast-and-forward path to `dwarf_apply_reg_state(&c->dwarf, ...)`. There is no RISC-V-specific branching.

## Dependencies
Depends on `unwind_i.h` and the common DWARF helper layer.

## Integration Points
Connects the public RISC-V API surface to generic DWARF register-state replay.

## Risks
Risk is mostly type coupling for the cursor and state blob.

## Test/Build Signals
Build signal is presence of the expected symbol; runtime signal is successful DWARF register-state replay on RISC-V frames.
