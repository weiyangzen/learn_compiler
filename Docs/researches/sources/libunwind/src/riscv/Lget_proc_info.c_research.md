# Research: sources/libunwind/src/riscv/Lget_proc_info.c

## Purpose
Thin local-only wrapper that compiles the shared RISC-V implementation from `Gget_proc_info.c` into the local build variant.

## Important APIs/Data Structures
No standalone runtime APIs beyond the inherited `unw_get_proc_info()` from `Gget_proc_info.c`. The only file-local mechanism is the `UNW_LOCAL_ONLY` compile-time gate.

## Control Flow
Compile-time only: define `UNW_LOCAL_ONLY`, include `<libunwind.h>`, and include `Gget_proc_info.c` when `!UNW_REMOTE_ONLY`. Fallback proc-info behavior is inherited unchanged.

## Dependencies
Directly depends on `<libunwind.h>` and `Gget_proc_info.c`; runtime dependencies come entirely from the shared body.

## Integration Points
Integrates one shared RISC-V implementation body into the local-only library without duplicating logic.

## Risks
Main risk is build-time drift between the wrapper and the included body’s macro assumptions. Functional issues usually originate in `Gget_proc_info.c`.

## Test/Build Signals
Build signal is structural: the file is a tiny wrapper and is validated indirectly by successful compilation and execution of `unw_get_proc_info()` in local-only builds.
