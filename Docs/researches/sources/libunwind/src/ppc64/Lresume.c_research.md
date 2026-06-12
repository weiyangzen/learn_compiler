# Research: sources/libunwind/src/ppc64/Lresume.c

## Purpose
Thin local-only wrapper that compiles the shared PPC64 implementation from `Gresume.c` into the local build variant.

## Important APIs/Data Structures
No standalone runtime APIs beyond the inherited `unw_resume()` from `Gresume.c`. The file-local mechanism is the `UNW_LOCAL_ONLY` preprocessor gate.

## Control Flow
Compile-time only: define `UNW_LOCAL_ONLY`, include `<libunwind.h>`, and include `Gresume.c` when `!UNW_REMOTE_ONLY`. This is the local-only build surface for machine-state restoration and local resume.

## Dependencies
Directly depends on `<libunwind.h>` and `Gresume.c`; runtime dependencies come from the included body.

## Integration Points
Integrates shared PPC64 logic into the local-only library so one implementation body serves both generic and local builds.

## Risks
Main risk is macro/build drift between the wrapper and `Gresume.c`. Functional regressions usually originate in the included source, not here.

## Test/Build Signals
Build signal is structural: the file is a tiny wrapper and is validated indirectly by successful compilation and execution of `unw_resume()` in local-only mode.
