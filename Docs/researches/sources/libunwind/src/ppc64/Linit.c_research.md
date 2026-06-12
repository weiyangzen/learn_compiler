# Research: sources/libunwind/src/ppc64/Linit.c

## Purpose
Thin local-only wrapper that compiles the shared PPC64 implementation from `Ginit.c` into the local build variant.

## Important APIs/Data Structures
No standalone runtime APIs beyond the inherited `ppc64_local_addr_space_init()` from `Ginit.c`. The file-local mechanism is the `UNW_LOCAL_ONLY` preprocessor gate.

## Control Flow
Compile-time only: define `UNW_LOCAL_ONLY`, include `<libunwind.h>`, and include `Ginit.c` when `!UNW_REMOTE_ONLY`. This is how the shared local accessor implementation is compiled into the local-only library.

## Dependencies
Directly depends on `<libunwind.h>` and `Ginit.c`; runtime dependencies come from the included body.

## Integration Points
Integrates shared PPC64 logic into the local-only library so one implementation body serves both generic and local builds.

## Risks
Main risk is macro/build drift between the wrapper and `Ginit.c`. Functional regressions usually originate in the included source, not here.

## Test/Build Signals
Build signal is structural: the file is a tiny wrapper and is validated indirectly by successful compilation and execution of `ppc64_local_addr_space_init()` in local-only mode.
