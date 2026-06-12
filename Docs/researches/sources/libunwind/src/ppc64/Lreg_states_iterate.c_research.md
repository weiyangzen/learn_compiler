# Research: sources/libunwind/src/ppc64/Lreg_states_iterate.c

## Purpose
Thin local-only wrapper that compiles the shared PPC64 implementation from `Greg_states_iterate.c` into the local build variant.

## Important APIs/Data Structures
No standalone runtime APIs beyond the inherited `unw_reg_states_iterate()` from `Greg_states_iterate.c`. The file-local mechanism is the `UNW_LOCAL_ONLY` preprocessor gate.

## Control Flow
Compile-time only: define `UNW_LOCAL_ONLY`, include `<libunwind.h>`, and include `Greg_states_iterate.c` when `!UNW_REMOTE_ONLY`. There is no file-local iteration logic.

## Dependencies
Directly depends on `<libunwind.h>` and `Greg_states_iterate.c`; runtime dependencies come from the included body.

## Integration Points
Integrates shared PPC64 logic into the local-only library so one implementation body serves both generic and local builds.

## Risks
Main risk is macro/build drift between the wrapper and `Greg_states_iterate.c`. Functional regressions usually originate in the included source, not here.

## Test/Build Signals
Build signal is structural: the file is a tiny wrapper and is validated indirectly by successful compilation and execution of `unw_reg_states_iterate()` in local-only mode.
