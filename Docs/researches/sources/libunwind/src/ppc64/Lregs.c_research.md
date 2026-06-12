# Research: sources/libunwind/src/ppc64/Lregs.c

## Purpose
Thin local-only wrapper that compiles the shared PPC64 implementation from `Gregs.c` into the local build variant.

## Important APIs/Data Structures
No standalone runtime APIs beyond the inherited `tdep_access_reg()/tdep_access_fpreg()` from `Gregs.c`. The file-local mechanism is the `UNW_LOCAL_ONLY` preprocessor gate.

## Control Flow
Compile-time only: define `UNW_LOCAL_ONLY`, include `<libunwind.h>`, and include `Gregs.c` when `!UNW_REMOTE_ONLY`. All PPC64 register semantics come from the shared body.

## Dependencies
Directly depends on `<libunwind.h>` and `Gregs.c`; runtime dependencies come from the included body.

## Integration Points
Integrates shared PPC64 logic into the local-only library so one implementation body serves both generic and local builds.

## Risks
Main risk is macro/build drift between the wrapper and `Gregs.c`. Functional regressions usually originate in the included source, not here.

## Test/Build Signals
Build signal is structural: the file is a tiny wrapper and is validated indirectly by successful compilation and execution of `tdep_access_reg()/tdep_access_fpreg()` in local-only mode.
