# Research: sources/libunwind/src/riscv/Lreg_states_iterate.c

## Purpose
Thin local-only wrapper that compiles the shared RISC-V implementation from `Greg_states_iterate.c` into the local build variant.

## Important APIs/Data Structures
No standalone runtime APIs beyond the inherited `unw_reg_states_iterate()` from `Greg_states_iterate.c`. The only file-local mechanism is the `UNW_LOCAL_ONLY` compile-time gate.

## Control Flow
Compile-time only: define `UNW_LOCAL_ONLY`, include `<libunwind.h>`, and include `Greg_states_iterate.c` when `!UNW_REMOTE_ONLY`. There is no file-local iterator logic.

## Dependencies
Directly depends on `<libunwind.h>` and `Greg_states_iterate.c`; runtime dependencies come entirely from the shared body.

## Integration Points
Integrates one shared RISC-V implementation body into the local-only library without duplicating logic.

## Risks
Main risk is build-time drift between the wrapper and the included body’s macro assumptions. Functional issues usually originate in `Greg_states_iterate.c`.

## Test/Build Signals
Build signal is structural: the file is a tiny wrapper and is validated indirectly by successful compilation and execution of `unw_reg_states_iterate()` in local-only builds.
