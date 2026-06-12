# Research: sources/llvm-project/compiler-rt/lib/orc/debug.h

## Purpose

`debug.h` declares and macro-wraps ORC runtime debug printing. It provides a low-overhead conditional debug interface that compiles to nothing in `NDEBUG` builds.

## Important APIs and Data Structures

In non-`NDEBUG` builds it declares `DebugTypes`, `DebugTypesAll`, `DebugTypesNone`, `initializeDebug`, `debugTypeEnabled`, and `printdbg`. It defines `ORC_RT_DEBUG_WITH_TYPE(TYPE, X)` and `ORC_RT_DEBUG(X)`.

## Control Flow

The macro loads the global debug-type state, initializes it on first use, exits if debugging is disabled, and executes the provided statement block when all debugging or the requested type is enabled. In release builds the macro expands to an empty `do while` block.

## Dependencies

The header depends on `<atomic>` and on `debug.cpp` for non-inline definitions. Callers using `ORC_RT_DEBUG(X)` must define `DEBUG_TYPE` before expansion.

## Integration Points

This header is used by platform and resolver code that needs optional tracing while keeping the runtime small. It is configured externally through the `ORC_RT_DEBUG` environment variable handled in `debug.cpp`.

## Risks

Debug expressions are not evaluated in release builds, so they must not contain required side effects. Call sites must avoid expensive argument construction unless placed inside the macro body. Concurrent debug output can interleave on stderr.

## Test and Build Signals

Build signals are successful compilation in both debug and release modes. Runtime signals are debug statements appearing only under matching `ORC_RT_DEBUG` settings and disappearing entirely in `NDEBUG` builds.
