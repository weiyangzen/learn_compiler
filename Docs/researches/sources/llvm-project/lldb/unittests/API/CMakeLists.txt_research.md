# Research: sources/llvm-project/lldb/unittests/API/CMakeLists.txt

## Purpose
Defines LLDB SB API unit tests and their API-specific compiler/link constraints.

## Important APIs/data structures
Uses `add_lldb_unittest(APITests ... SBAPITEST LINK_LIBS liblldb)` with `SBCommandInterpreterTest.cpp`, `SBLineEntryTest.cpp`, `SBMutexTest.cpp`, and `SBBreakpointClearConditionTest.cpp`. It probes compiler support for documentation warnings and appends Python RPATH when needed.

## Control flow
CMake creates the `APITests` target, links against `liblldb`, adds `-Wdocumentation` when supported, suppresses a temporary documentation deprecation warning when supported, and optionally sets build RPATH from `Python3_RPATH`.

## Dependencies
Depends on LLDB unit-test CMake helpers, `liblldb`, CMake compiler-flag checks, and Python RPATH configuration.

## Integration points
Integrated only on non-Windows builds by the top-level unittests file because tests linked against libLLDB are disabled on Windows there.

## Risks
The `SBAPITEST` marker is required because normal unit tests are forbidden from linking `liblldb`. Documentation-warning enforcement means public API headers can break this target through comment diagnostics.

## Test/build signals
Build signals include successful `APITests` target creation, clean API-header documentation warnings, and correct runtime library path setup for Python-linked builds.
