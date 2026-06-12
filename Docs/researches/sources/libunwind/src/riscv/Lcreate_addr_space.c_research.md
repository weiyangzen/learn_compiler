# Research: sources/libunwind/src/riscv/Lcreate_addr_space.c

## Purpose
Thin local-only wrapper that compiles the shared RISC-V implementation from `Gcreate_addr_space.c` into the local build variant.

## Important APIs/Data Structures
No standalone runtime APIs beyond the inherited `unw_create_addr_space()` from `Gcreate_addr_space.c`. The only file-local mechanism is the `UNW_LOCAL_ONLY` compile-time gate.

## Control Flow
Compile-time only: define `UNW_LOCAL_ONLY`, include `<libunwind.h>`, and include `Gcreate_addr_space.c` when `!UNW_REMOTE_ONLY`. In local-only mode the shared body takes the early `NULL` return path.

## Dependencies
Directly depends on `<libunwind.h>` and `Gcreate_addr_space.c`; runtime dependencies come entirely from the shared body.

## Integration Points
Integrates one shared RISC-V implementation body into the local-only library without duplicating logic.

## Risks
Main risk is build-time drift between the wrapper and the included body’s macro assumptions. Functional issues usually originate in `Gcreate_addr_space.c`.

## Test/Build Signals
Build signal is structural: the file is a tiny wrapper and is validated indirectly by successful compilation and execution of `unw_create_addr_space()` in local-only builds.
