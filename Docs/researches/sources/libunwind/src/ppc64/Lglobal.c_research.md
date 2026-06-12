# Research: sources/libunwind/src/ppc64/Lglobal.c

## Purpose
Thin local-only wrapper that compiles the shared PPC64 implementation from `Gglobal.c` into the local build variant.

## Important APIs/Data Structures
No standalone runtime APIs beyond the inherited `tdep_init()` from `Gglobal.c`. The file-local mechanism is the `UNW_LOCAL_ONLY` preprocessor gate.

## Control Flow
Compile-time only: define `UNW_LOCAL_ONLY`, include `<libunwind.h>`, and include `Gglobal.c` when `!UNW_REMOTE_ONLY`. This wrapper just emits the local-only variant of the shared backend-global code.

## Dependencies
Directly depends on `<libunwind.h>` and `Gglobal.c`; runtime dependencies come from the included body.

## Integration Points
Integrates shared PPC64 logic into the local-only library so one implementation body serves both generic and local builds.

## Risks
Main risk is macro/build drift between the wrapper and `Gglobal.c`. Functional regressions usually originate in the included source, not here.

## Test/Build Signals
Build signal is structural: the file is a tiny wrapper and is validated indirectly by successful compilation and execution of `tdep_init()` in local-only mode.
