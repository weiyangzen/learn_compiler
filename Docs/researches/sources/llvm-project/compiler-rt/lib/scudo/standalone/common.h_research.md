# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/common.h

## Purpose
`common.h` is the shared utility and platform abstraction header for Scudo standalone. It defines low-level arithmetic helpers, randomness utilities, page-size accessors, platform memory mapping declarations, logging hooks, allocator option enums, and fill/release modes.

## Important APIs/data structures
Important helpers include `bit_cast`, `isPowerOfTwo`, `roundUp`, `roundDown`, `isAligned`, `getMostSignificantSetBitIndex`, `roundUpPowerOfTwo`, `getRandomU32`, `shuffle`, and `computePercentage`. Platform APIs include `getPageSize`, `getNumberOfCPUs`, `getEnv`, `getMonotonicTime`, `getThreadID`, `getRandom`, `map`, `unmap`, `setMemoryPermission`, and `releasePagesToOS`. Shared types include `BlockInfo`, `Option`, `ReleaseToOS`, and `FillContentsMode`.

## Control flow
Most functions are inline and called directly from allocator hot paths. Page-size access uses either compile-time constants or cached runtime values. Mapping flags such as `MAP_NOACCESS`, `MAP_RESIZABLE`, `MAP_MEMTAG`, and `MAP_PRECOMMIT` are passed down to platform implementations.

## Dependencies
It depends on `internal_defs.h` and includes platform-specific `fuchsia.h`, `linux.h`, and `trusty.h` to expose `MapPlatformData`.

## Integration points
Primary, secondary, memory-map wrappers, flags, allocator initialization, MTE support, and diagnostics all depend on these shared helpers and enums.

## Risks
Many helpers assume power-of-two boundaries through debug checks. Misusing map flags or calling cached page-size access before initialization can produce hard allocator failures. `MaxRandomLength` constrains entropy requests to 256 bytes.

## Test/build signals
Every Scudo build compiles this header. Arithmetic and mapping bugs surface through allocator unit tests, fuzzers, platform builds, and release-to-OS tests.
