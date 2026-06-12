# Research: sources/libunwind/src/hppa/Lapply_reg_state.c

## Purpose
Instantiates the HPPA `unw_apply_reg_state()` implementation for the local build configuration.

## Important APIs/Data Structures
Includes `<libunwind.h>` and `Gapply_reg_state.c`, inheriting the wrapper over `dwarf_apply_reg_state()`.

## Control Flow
No standalone runtime logic exists here beyond the included generic HPPA implementation.

## Dependencies
Depends on `libunwind.h` and `Gapply_reg_state.c`.

## Integration Points
Part of the HPPA local-wrapper pattern, ensuring the local library exposes the same reg-state application API.

## Risks
Behavior changes are indirect and come from the included `G` file, not this wrapper.

## Test/Build Signals
Indirectly validated by local reg-state iteration/application tests.
