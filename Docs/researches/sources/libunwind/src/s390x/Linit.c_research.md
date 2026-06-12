# Research: sources/libunwind/src/s390x/Linit.c

## Purpose
Thin local-only wrapper that compiles the shared S390X implementation from `Ginit.c` into the local build variant.

## Important APIs/Data Structures
No standalone runtime APIs beyond the inherited `s390x_local_addr_space_init()` from `Ginit.c`. The file-local mechanism is the `UNW_LOCAL_ONLY` compile-time gate.

## Control Flow
Compile-time only: define `UNW_LOCAL_ONLY`, include `<libunwind.h>`, and include `Ginit.c` when `!UNW_REMOTE_ONLY`. This is how the shared local accessor implementation becomes part of the local-only library.

## Dependencies
Directly depends on `<libunwind.h>` and `Ginit.c`; runtime behavior comes from the shared body.

## Integration Points
Integrates one shared S390X implementation body into the local-only library without duplicating logic.

## Risks
Main risk is build-time drift between wrapper assumptions and the included body’s macro expectations. Functional issues usually live in `Ginit.c`.

## Test/Build Signals
Build signal is structural: the file is a tiny include wrapper. Validation comes indirectly from successful compilation and execution of `s390x_local_addr_space_init()` in local-only builds.
