# Research: sources/libunwind/tests/crasher.c

## Purpose
Generates a controlled crash and optionally emits a map of executable mappings for coredump-unwinding tests.

## Important APIs/Data Structures
`write_maps()` for Linux or FreeBSD, `sysctl()` on FreeBSD, and the helper functions `a()`, `b()`, `c()` forming the crash chain.

## Control Flow
If a filename is supplied, the program writes the executable-memory map so an external coredump test can resolve module load addresses. It then enters `b(0)`, recursively routes through the alias `c()`, and dereferences address `32` in `a()` to crash.

## Dependencies
Uses procfs on Linux or `KERN_PROC_VMMAP` on FreeBSD, plus compiler attributes to preserve the intended stack shape.

## Integration Points
Built as `crasher` only when coredump support is enabled, and invoked by wrapper scripts named in `tests/Makefile.am` such as `run-coredump-unwind`.

## Risks
The file deliberately relies on crash behavior and mapping enumeration that differ by OS. Compiler inlining is also explicitly constrained so the expected frame chain survives optimization.

## Test/Build Signals
Referenced by coredump-related targets and scripts in `Makefile.am`.
