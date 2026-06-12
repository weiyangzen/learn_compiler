# Research: sources/llvm-project/lldb/test/API/tools/lldb-dap/exception/asan/Makefile

## Purpose
This Makefile describes the build fixture for the lldb-dap `asan` test area, supporting tests for AddressSanitizer exception reporting through lldb-dap. It declares which C/C++ sources, shared libraries, compiler flags, linker flags, or sanitizer settings the API harness should use.

## Important APIs/data structures
- Build variables: `CXX_SOURCES=main.cpp`, `CXXFLAGS_EXTRAS=-fsanitize=address -g`, `LD_EXTRAS=-fsanitize=address`.
- Custom rules/targets: none.
- Included make fragments: `Makefile.rules`.

## Control flow
- The test harness reads these variable assignments, expands any custom targets, and then delegates common compilation/linking behavior to included rules.
- With no custom targets, build flow is declarative: source variables and flags are consumed by the shared LLDB test Makefile rules.

## Dependencies
- Declared dependencies/settings: `CXX_SOURCES` -> `main.cpp`; `CXXFLAGS_EXTRAS` -> `-fsanitize=address -g`; `LD_EXTRAS` -> `-fsanitize=address`.
- The common build behavior is externalized through the included Makefile fragments named in this file; this report does not inspect those external fragments.

## Integration points
- Integrates with LLDB API tests by producing the executable, shared library, sanitizer build, or support artifact that the neighboring DAP tests launch or inspect.
- Variables such as `C_SOURCES`, `CXX_SOURCES`, `DYLIB_*`, `LD_EXTRAS`, and sanitizer flags are the contract between the fixture source files and the test runner build system.

## Risks
- dynamic-library and rpath settings can be platform-sensitive.
- sanitizer availability and diagnostics can vary by compiler and host.
- extra flags can affect debug info quality, optimization, or warning behavior.

## Test/build signals
- Build signal is successful expansion of `CXX_SOURCES`, `CXXFLAGS_EXTRAS`, `LD_EXTRAS` followed by the common test build rules without missing-source or link errors.
- Test signal comes from the neighboring Python DAP tests successfully launching or using the produced artifact.
