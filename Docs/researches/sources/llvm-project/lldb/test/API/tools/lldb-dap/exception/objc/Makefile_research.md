# Research: sources/llvm-project/lldb/test/API/tools/lldb-dap/exception/objc/Makefile

## Purpose
This Makefile describes the build fixture for the lldb-dap `objc` test area, supporting tests for Objective-C exception breakpoint integration. It declares which C/C++ sources, shared libraries, compiler flags, linker flags, or sanitizer settings the API harness should use.

## Important APIs/data structures
- Build variables: `OBJC_SOURCES=main.m`, `CFLAGS_EXTRAS=-w -fobjc-exceptions`, `USE_SYSTEM_STDLIB=1`, `LD_EXTRAS=-framework Foundation`.
- Custom rules/targets: none.
- Included make fragments: `Makefile.rules`.

## Control flow
- The test harness reads these variable assignments, expands any custom targets, and then delegates common compilation/linking behavior to included rules.
- With no custom targets, build flow is declarative: source variables and flags are consumed by the shared LLDB test Makefile rules.

## Dependencies
- Declared dependencies/settings: `OBJC_SOURCES` -> `main.m`; `CFLAGS_EXTRAS` -> `-w -fobjc-exceptions`; `LD_EXTRAS` -> `-framework Foundation`.
- The common build behavior is externalized through the included Makefile fragments named in this file; this report does not inspect those external fragments.

## Integration points
- Integrates with LLDB API tests by producing the executable, shared library, sanitizer build, or support artifact that the neighboring DAP tests launch or inspect.
- Variables such as `C_SOURCES`, `CXX_SOURCES`, `DYLIB_*`, `LD_EXTRAS`, and sanitizer flags are the contract between the fixture source files and the test runner build system.

## Risks
- dynamic-library and rpath settings can be platform-sensitive.
- extra flags can affect debug info quality, optimization, or warning behavior.

## Test/build signals
- Build signal is successful expansion of `OBJC_SOURCES`, `CFLAGS_EXTRAS`, `USE_SYSTEM_STDLIB`, `LD_EXTRAS` followed by the common test build rules without missing-source or link errors.
- Test signal comes from the neighboring Python DAP tests successfully launching or using the produced artifact.
