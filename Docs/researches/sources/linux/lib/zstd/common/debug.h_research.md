# Research: sources/linux/lib/zstd/common/debug.h

## Purpose
`debug.h` defines Zstd's assertion, runtime logging, and compile-time assertion macros, with behavior controlled by `DEBUGLEVEL`.

## Important APIs/Data Structures
- `DEBUG_STATIC_ASSERT(c)` performs a function-scope compile-time assertion.
- `assert()` is enabled via `zstd_deps.h` when `DEBUGLEVEL >= 1`, otherwise disabled if not already defined.
- `g_debuglevel`, `RAWLOG(l, ...)`, and `DEBUGLOG(l, ...)` are active when `DEBUGLEVEL >= 2`.
- Stringification helpers support file/line log prefixes.

## Control Flow
The preprocessor selects disabled, assert-only, or logging-enabled behavior. Runtime logging macros compare the requested level with `g_debuglevel` before calling `ZSTD_DEBUG_PRINT`.

## Dependencies
When needed, the header requests assert or IO facilities from `zstd_deps.h`. It does not depend on the rest of Zstd common code.

## Integration Points
Common, compression, decompression, bitstream, and error headers use `assert()`, `DEBUG_STATIC_ASSERT()`, `RAWLOG()`, and `DEBUGLOG()` for diagnostics without paying runtime cost in release builds.

## Risks
At `DEBUGLEVEL >= 2`, logging uses a global mutable level and is not thread-safe. Disabled asserts remove runtime validation, so callers must not rely on assertions for production error handling.

## Test/Build Signals
Compile with `DEBUGLEVEL=0`, `1`, and `2+`. Logging builds should link with `debug.c`; release builds should optimize macros away.
