# Research: sources/libunwind/src/s390x/Lglobal.c

## Purpose
Thin local-only wrapper that compiles the shared S390X implementation from `Gglobal.c` into the local build variant.

## Important APIs/Data Structures
No standalone runtime APIs beyond the inherited `tdep_init()` from `Gglobal.c`. The file-local mechanism is the `UNW_LOCAL_ONLY` compile-time gate.

## Control Flow
Compile-time only: define `UNW_LOCAL_ONLY`, include `<libunwind.h>`, and include `Gglobal.c` when `!UNW_REMOTE_ONLY`. This wrapper includes `config.h` before the shared body so feature macros remain available.

## Dependencies
Directly depends on `<libunwind.h>` and `Gglobal.c`; runtime behavior comes from the shared body.

## Integration Points
Integrates one shared S390X implementation body into the local-only library without duplicating logic.

## Risks
Main risk is build-time drift between wrapper assumptions and the included body’s macro expectations. Functional issues usually live in `Gglobal.c`.

## Test/Build Signals
Build signal is structural: the file is a tiny include wrapper. Validation comes indirectly from successful compilation and execution of `tdep_init()` in local-only builds.
