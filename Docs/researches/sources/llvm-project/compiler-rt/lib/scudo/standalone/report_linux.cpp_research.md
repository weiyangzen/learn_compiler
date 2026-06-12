# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/report_linux.cpp

## Purpose
`report_linux.cpp` implements Linux and Trusty fatal diagnostics for internal memory mapping failures.

## Important APIs and Data Structures
The file defines `reportMapError`, `reportUnmapError`, and `reportProtectError` inside `#if SCUDO_LINUX || SCUDO_TRUSTY`. Each builds a `ScopedString` containing `strerror(errno)` and relevant address, size, protection, or requested-size details.

## Control Flow
Each function formats a complete `Scudo ERROR:` message and terminates by calling `reportRawError`. `reportMapError` conditionally includes the requested size in kilobytes when `SizeIfOOM` is nonzero.

## Dependencies
Direct dependencies are platform selection macros, common definitions, internal definitions, generic reporting, Linux report declarations, `ScopedString`, and C library `errno`, `stdlib.h`, and `string.h`.

## Integration Points
Linux and Trusty memory-map code can call these helpers when `map`, `unmap`, or protection changes fail. The functions integrate with the generic report stack through `reportRawError`.

## Risks
The diagnostics depend on `errno` still reflecting the failed system call. Calls outside the Linux/Trusty build conditions are not compiled, so platform code must include the correct platform-specific reporting header.

## Test and Build Signals
Build coverage is platform-gated. Map-related unit tests and death tests on Linux/Trusty exercise failure paths when fault injection or invalid parameters trigger map/protect/unmap failures.
