# Research: sources/libunwind/src/riscv/Lstep.c

## Purpose
Thin local-only wrapper that compiles the shared RISC-V implementation from `Gstep.c` into the local build variant.

## Important APIs/Data Structures
No standalone runtime APIs beyond the inherited `unw_step()` from `Gstep.c`. The only file-local mechanism is the `UNW_LOCAL_ONLY` compile-time gate.

## Control Flow
Compile-time only: define `UNW_LOCAL_ONLY`, include `<libunwind.h>`, and include `Gstep.c` when `!UNW_REMOTE_ONLY`. DWARF stepping, signal-frame recovery, and RA fallback all come from the shared body.

## Dependencies
Directly depends on `<libunwind.h>` and `Gstep.c`; runtime dependencies come entirely from the shared body.

## Integration Points
Integrates one shared RISC-V implementation body into the local-only library without duplicating logic.

## Risks
Main risk is build-time drift between the wrapper and the included body’s macro assumptions. Functional issues usually originate in `Gstep.c`.

## Test/Build Signals
Build signal is structural: the file is a tiny wrapper and is validated indirectly by successful compilation and execution of `unw_step()` in local-only builds.
