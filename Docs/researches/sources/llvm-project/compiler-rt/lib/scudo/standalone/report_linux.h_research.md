# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/report_linux.h

## Purpose
`report_linux.h` declares Linux and Trusty-specific fatal report functions for internal map, unmap, and memory-protection failures.

## Important APIs and Data Structures
The header declares `reportMapError(uptr SizeIfOOM = 0)`, `reportUnmapError(uptr Addr, uptr Size)`, and `reportProtectError(uptr Addr, uptr Size, int Prot)`, all marked noreturn and available only when `SCUDO_LINUX || SCUDO_TRUSTY`.

## Control Flow
There is no implementation flow in the header. The conditional compilation block ensures consumers only see these declarations on supported platforms.

## Dependencies
The header depends on `platform.h` for platform macros and `internal_defs.h` for types and noreturn annotations.

## Integration Points
Linux/Trusty memory mapping code includes this header to route fatal system-call failures into Scudo's generic report termination path implemented by `report_linux.cpp` and `report.cpp`.

## Risks
Code that assumes these declarations exist unconditionally will fail on non-Linux platforms. The default `SizeIfOOM` value is useful for OOM diagnostics but requires callers to pass zero for non-OOM map failures.

## Test and Build Signals
Build coverage is platform-specific. The declarations are compiled when Linux or Trusty Scudo runtime objects are built.
