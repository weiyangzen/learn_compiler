# Research: sources/libunwind/src/ppc64/Lapply_reg_state.c

## Purpose
Thin local-only wrapper that compiles the shared PPC64 implementation from `Gapply_reg_state.c` into the local build variant.

## Important APIs/Data Structures
No standalone runtime APIs beyond the inherited `unw_apply_reg_state()` from `Gapply_reg_state.c`. The file-local mechanism is the `UNW_LOCAL_ONLY` preprocessor gate.

## Control Flow
Compile-time only: define `UNW_LOCAL_ONLY`, include `<libunwind.h>`, and include `Gapply_reg_state.c` when `!UNW_REMOTE_ONLY`. The runtime semantics remain entirely in the shared body.

## Dependencies
Directly depends on `<libunwind.h>` and `Gapply_reg_state.c`; runtime dependencies come from the included body.

## Integration Points
Integrates shared PPC64 logic into the local-only library so one implementation body serves both generic and local builds.

## Risks
Main risk is macro/build drift between the wrapper and `Gapply_reg_state.c`. Functional regressions usually originate in the included source, not here.

## Test/Build Signals
Build signal is structural: the file is a tiny wrapper and is validated indirectly by successful compilation and execution of `unw_apply_reg_state()` in local-only mode.
