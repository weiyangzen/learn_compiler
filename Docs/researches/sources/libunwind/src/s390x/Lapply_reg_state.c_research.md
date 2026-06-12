# Research: sources/libunwind/src/s390x/Lapply_reg_state.c

## Purpose
Thin local-only wrapper that compiles the shared S390X implementation from `Gapply_reg_state.c` into the local build variant.

## Important APIs/Data Structures
No standalone runtime APIs beyond the inherited `unw_apply_reg_state()` from `Gapply_reg_state.c`. The file-local mechanism is the `UNW_LOCAL_ONLY` compile-time gate.

## Control Flow
Compile-time only: define `UNW_LOCAL_ONLY`, include `<libunwind.h>`, and include `Gapply_reg_state.c` when `!UNW_REMOTE_ONLY`. No file-local runtime logic beyond inclusion.

## Dependencies
Directly depends on `<libunwind.h>` and `Gapply_reg_state.c`; runtime behavior comes from the shared body.

## Integration Points
Integrates one shared S390X implementation body into the local-only library without duplicating logic.

## Risks
Main risk is build-time drift between wrapper assumptions and the included body’s macro expectations. Functional issues usually live in `Gapply_reg_state.c`.

## Test/Build Signals
Build signal is structural: the file is a tiny include wrapper. Validation comes indirectly from successful compilation and execution of `unw_apply_reg_state()` in local-only builds.
