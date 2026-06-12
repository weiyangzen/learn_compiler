# Research: sources/llvm-project/lldb/test/API/functionalities/breakpoint/global_constructor/Makefile

## Purpose
- This Makefile configures the local build fixture for LLDB breakpoint functionality coverage for global constructor.
- It declares source files, flags, executable/library settings, or linker extras consumed by shared LLDB API-test rules.

## Important APIs/Data Structures
- Build variables/rules: `DYLIB_NAME := foo`, `DYLIB_CXX_SOURCES := foo.cpp`, `CXX_SOURCES := main.cpp`.
- Shared build-rule inclusion: `include Makefile.rules`.

## Control Flow
- The LLDB API test harness invokes make in this directory; local variables select fixture inputs before `Makefile.rules` handles compilation and linking.

## Dependencies
- Depends on repository `Makefile.rules` plus each source, object, framework, or dylib named in the variable assignments.

## Integration Points
- Provides the build contract consumed by adjacent Python tests through `self.build()` or the standard API-test setup.

## Risks
- Dylib-only configuration must match what completion/loader tests expect to discover.

## Test and Build Signals
- Build signal: the LLDB API test runner compiles the declared fixture via `Makefile.rules` without missing-source, flag, or link errors.
