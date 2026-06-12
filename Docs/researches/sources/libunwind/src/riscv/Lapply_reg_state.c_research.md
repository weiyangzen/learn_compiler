# Research: sources/libunwind/src/riscv/Lapply_reg_state.c

## Purpose
Thin local-only wrapper that compiles the shared RISC-V implementation from `Gapply_reg_state.c` into the local build variant.

## Important APIs/Data Structures
No standalone runtime APIs beyond the inherited `unw_apply_reg_state()` from `Gapply_reg_state.c`. The only file-local mechanism is the `UNW_LOCAL_ONLY` compile-time gate.

## Control Flow
Compile-time only: define `UNW_LOCAL_ONLY`, include `<libunwind.h>`, and include `Gapply_reg_state.c` when `!UNW_REMOTE_ONLY`. No file-local runtime logic beyond inclusion.

## Dependencies
Directly depends on `<libunwind.h>` and `Gapply_reg_state.c`; runtime dependencies come entirely from the shared body.

## Integration Points
Integrates one shared RISC-V implementation body into the local-only library without duplicating logic.

## Risks
Main risk is build-time drift between the wrapper and the included body’s macro assumptions. Functional issues usually originate in `Gapply_reg_state.c`.

## Test/Build Signals
Build signal is structural: the file is a tiny wrapper and is validated indirectly by successful compilation and execution of `unw_apply_reg_state()` in local-only builds.
