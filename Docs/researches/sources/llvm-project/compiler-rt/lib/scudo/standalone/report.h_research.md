# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/report.h

## Purpose
`report.h` declares the fatal reporting interface used across the standalone Scudo allocator.

## Important APIs and Data Structures
The header exposes noreturn report functions grouped by generic errors, flags, chunk headers, sanity checks, combined allocator errors, and C wrapper errors. It defines `AllocatorAction` with `Recycling`, `Deallocating`, `Reallocating`, and `Sizing` values so messages can describe the operation that failed.

## Control Flow
This file has no implementation flow. It establishes the contract that all listed reports are fatal unless a caller documents otherwise. Implementations in `report.cpp` format and terminate.

## Dependencies
It depends only on `internal_defs.h` for core integer types and `NORETURN` annotations.

## Integration Points
Allocator, chunk, wrapper, primary, secondary, and platform code include this header to report unrecoverable misuse or internal failures. The platform-specific Linux report header is separate and handles map/protect/unmap diagnostics.

## Risks
Because the declarations are noreturn, incorrect use in nonfatal situations would make recovery impossible. Function signatures need to stay synchronized with `report.cpp`; the aligned allocation declaration order is notable because the header uses `reportInvalidAlignedAllocAlignment(uptr Size, uptr Alignment)` while the implementation names parameters as alignment then size.

## Test and Build Signals
Compile coverage comes from every unit that includes fatal checks. Death tests and report tests validate behavior through the implementations.
