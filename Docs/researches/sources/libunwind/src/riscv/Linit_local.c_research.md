# Research: sources/libunwind/src/riscv/Linit_local.c

## Purpose
Thin local-only wrapper that compiles the shared RISC-V implementation from `Ginit_local.c` into the local build variant.

## Important APIs/Data Structures
No standalone runtime APIs beyond the inherited `unw_init_local()` from `Ginit_local.c`. The only file-local mechanism is the `UNW_LOCAL_ONLY` compile-time gate.

## Control Flow
Compile-time only: define `UNW_LOCAL_ONLY`, include `<libunwind.h>`, and include `Ginit_local.c` when `!UNW_REMOTE_ONLY`. The included body is specifically meaningful for local-context initialization.

## Dependencies
Directly depends on `<libunwind.h>` and `Ginit_local.c`; runtime dependencies come entirely from the shared body.

## Integration Points
Integrates one shared RISC-V implementation body into the local-only library without duplicating logic.

## Risks
Main risk is build-time drift between the wrapper and the included body’s macro assumptions. Functional issues usually originate in `Ginit_local.c`.

## Test/Build Signals
Build signal is structural: the file is a tiny wrapper and is validated indirectly by successful compilation and execution of `unw_init_local()` in local-only builds.
