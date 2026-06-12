# Research: sources/libunwind/src/riscv/Lis_signal_frame.c

## Purpose
Thin local-only wrapper that compiles the shared RISC-V implementation from `Gis_signal_frame.c` into the local build variant.

## Important APIs/Data Structures
No standalone runtime APIs beyond the inherited `unw_is_signal_frame()` from `Gis_signal_frame.c`. The only file-local mechanism is the `UNW_LOCAL_ONLY` compile-time gate.

## Control Flow
Compile-time only: define `UNW_LOCAL_ONLY`, include `<libunwind.h>`, and include `Gis_signal_frame.c` when `!UNW_REMOTE_ONLY`. Signal-frame detection logic is inherited unchanged.

## Dependencies
Directly depends on `<libunwind.h>` and `Gis_signal_frame.c`; runtime dependencies come entirely from the shared body.

## Integration Points
Integrates one shared RISC-V implementation body into the local-only library without duplicating logic.

## Risks
Main risk is build-time drift between the wrapper and the included body’s macro assumptions. Functional issues usually originate in `Gis_signal_frame.c`.

## Test/Build Signals
Build signal is structural: the file is a tiny wrapper and is validated indirectly by successful compilation and execution of `unw_is_signal_frame()` in local-only builds.
