# Research: sources/llvm-project/compiler-rt/lib/orc/debug.cpp

## Purpose

`debug.cpp` implements debug-output support for non-`NDEBUG` ORC runtime builds. It reads `ORC_RT_DEBUG`, stores the enabled debug-type filter, matches comma-separated type names, and prints formatted diagnostics to stderr.

## Important APIs and Data Structures

The implemented globals are `DebugTypes`, `DebugTypesAll`, and `DebugTypesNone`. The functions are `initializeDebug`, `debugTypeEnabled`, and `printdbg`, all inside `orc_rt` and compiled only when assertions/debug support are enabled.

## Control Flow

The first debug macro use loads `DebugTypes`; if unset, `initializeDebug` reads `ORC_RT_DEBUG`. A value of `1` enables all debug types, a non-empty string enables comma-separated named types, and an absent or empty value disables debug output. `debugTypeEnabled` scans the comma-separated list for an exact type match. `printdbg` forwards varargs to `vfprintf(stderr, ...)`.

## Dependencies

The file depends on `debug.h`, atomics declared there, C environment and string APIs, assertions, varargs, and stdio.

## Integration Points

Platform files can define `DEBUG_TYPE` and use `ORC_RT_DEBUG`/`ORC_RT_DEBUG_WITH_TYPE` to emit diagnostics without changing release behavior. The environment variable provides runtime control for local debugging of ORC runtime behavior.

## Risks

The feature is compiled out under `NDEBUG`, so relying on it for production diagnostics is unsafe. The debug-type pointer may reference environment storage, and matching is exact comma-list matching. Output is unsynchronized stderr text from potentially multiple threads.

## Test and Build Signals

Build signals include no definitions emitted for release builds and successful linkage for debug builds. Runtime signals include `ORC_RT_DEBUG=1` enabling all debug prints, named filters enabling only matching types, and empty/unset variables suppressing output.
