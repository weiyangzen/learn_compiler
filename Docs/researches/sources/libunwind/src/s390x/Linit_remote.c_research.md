# Research: sources/libunwind/src/s390x/Linit_remote.c

## Purpose
Thin local-only wrapper that compiles the shared S390X implementation from `Ginit_remote.c` into the local build variant.

## Important APIs/Data Structures
No standalone runtime APIs beyond the inherited `unw_init_remote()` from `Ginit_remote.c`. The file-local mechanism is the `UNW_LOCAL_ONLY` compile-time gate.

## Control Flow
Compile-time only: define `UNW_LOCAL_ONLY`, include `<libunwind.h>`, and include `Ginit_remote.c` when `!UNW_REMOTE_ONLY`. Remote initialization semantics come entirely from the shared implementation.

## Dependencies
Directly depends on `<libunwind.h>` and `Ginit_remote.c`; runtime behavior comes from the shared body.

## Integration Points
Integrates one shared S390X implementation body into the local-only library without duplicating logic.

## Risks
Main risk is build-time drift between wrapper assumptions and the included body’s macro expectations. Functional issues usually live in `Ginit_remote.c`.

## Test/Build Signals
Build signal is structural: the file is a tiny include wrapper. Validation comes indirectly from successful compilation and execution of `unw_init_remote()` in local-only builds.
