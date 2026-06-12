# Research: sources/llvm-project/lldb/test/API/functionalities/breakpoint/step_over_breakpoint/Makefile

## Purpose
- This Makefile configures the local build fixture for LLDB breakpoint functionality coverage for step over breakpoint.
- It declares source files, flags, executable/library settings, or linker extras consumed by shared LLDB API-test rules.

## Important APIs/Data Structures
- Build variables/rules: `CXX_SOURCES := main.cpp`, `CXXFLAGS_EXTRAS := -debug inline-debug-info`.
- Shared build-rule inclusion: `include Makefile.rules`.

## Control Flow
- The LLDB API test harness invokes make in this directory; local variables select fixture inputs before `Makefile.rules` handles compilation and linking.

## Dependencies
- Depends on repository `Makefile.rules` plus each source, object, framework, or dylib named in the variable assignments.

## Integration Points
- Provides the build contract consumed by adjacent Python tests through `self.build()` or the standard API-test setup.

## Risks
- Compiler flags can alter debug-info layout and breakpoint location counts.

## Test and Build Signals
- Build signal: the LLDB API test runner compiles the declared fixture via `Makefile.rules` without missing-source, flag, or link errors.
