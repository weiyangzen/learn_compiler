# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/flags.cpp

## Purpose
`flags.cpp` owns Scudo runtime flag storage, default initialization, registration with the parser, and multi-source option parsing.

## Important APIs/data structures
`getFlags()` returns a process-local static `Flags`. `Flags::setDefaults()` expands `flags.inc` and optional GWP-ASan options. `registerFlags()` registers each flag name, description, type, and storage pointer. `initFlags()` applies defaults, compile-time `SCUDO_DEFAULT_OPTIONS`, weak `__scudo_default_options()`, `SCUDO_OPTIONS`, and `SCUDO_ALLOCATION_RING_BUFFER_SIZE`.

## Control flow
Allocator initialization calls `initFlags()`. Defaults are applied first, then each later source can override earlier values through the same `FlagParser`. The separate ring-buffer environment variable maps directly to `allocation_ring_buffer_size`.

## Dependencies
It depends on `flags.h`, `common.h`, `flags_parser.h`, and public `scudo/interface.h` for `__scudo_default_options`.

## Integration points
`combined.h` reads parsed flags to configure quarantine, fill behavior, mismatch checks, release interval, memory tagging, and ring-buffer tracking. GWP-ASan options are registered when hooks are enabled.

## Risks
Parsing order determines override behavior. Invalid values call reporting paths from the parser. The weak default-options hook can affect allocator behavior before user environment variables are read.

## Test/build signals
Flag parser tests, allocator startup tests with `SCUDO_OPTIONS`, builds with `SCUDO_DEFAULT_OPTIONS`, and GWP-ASan-enabled builds provide coverage.
