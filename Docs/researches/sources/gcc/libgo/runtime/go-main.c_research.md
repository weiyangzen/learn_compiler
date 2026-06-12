# Research: sources/gcc/libgo/runtime/go-main.c

## Purpose
This is the ordinary C `main` entry point for a gccgo-compiled Go program.

## Important APIs/Data Structures
The function `main(int argc, char **argv)` is the only executable API here. It touches runtime globals such as `runtime_isarchive`, `runtime_isstarted`, `runtime_iscgo`, and `__go_end`, then calls runtime startup routines including `runtime_ginit`, `runtime_cpuinit`, `runtime_check`, `runtime_args`, `runtime_osinit`, `runtime_schedinit`, `__go_go`, and `runtime_mstart`.

## Control Flow
Startup is linear: mark the binary as non-archive mode, return early if the runtime somehow started already, flag cgo mode when needed, record `_end`, run runtime initialization steps, start `runtime_main` on a goroutine, and transfer control to the current machine scheduler with `runtime_mstart`. The trailing `abort()` is an unreachable guard if runtime startup returns unexpectedly.

## Dependencies
It depends on the runtime bootstrap API surface, the `_end` linker symbol, and optional libc support like `<fpu_control.h>` on some systems.

## Integration Points
This is the handoff point from the host ABI into the Go runtime for normal executables. It is the executable counterpart to `go-libmain.c`’s library constructor path.

## Risks
Because all runtime initialization ordering is encoded here, any change in bootstrap prerequisites must be reflected precisely. Early-returning when `runtime_isstarted` is already true is also a defensive edge case that can hide abnormal reentry.

## Test/Build Signals
Validation is mostly indirect: successful libgo/runtime build for supported targets plus runtime tests that exercise the exported symbol or startup path.
