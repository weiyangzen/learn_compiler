# Research: sources/libunwind/src/hppa/Lreg_states_iterate.c

## Purpose
Instantiates HPPA register-state iteration for the local build.

## Important APIs/Data Structures
Includes `<libunwind.h>` and `Greg_states_iterate.c`, exposing `unw_reg_states_iterate()`.

## Control Flow
No independent logic; it forwards to the generic HPPA wrapper over `dwarf_reg_states_iterate()`.

## Dependencies
Depends on `libunwind.h` and the included implementation.

## Integration Points
Completes the local HPPA public API for capturing register-state intervals.

## Risks
Only wrapper-level maintenance risk.

## Test/Build Signals
Indirectly validated by local reg-state iteration tests.
