# Research: sources/llvm-project/lldb/test/API/functionalities/breakpoint/objc/Makefile

## Purpose
- This Makefile configures the local build fixture for LLDB breakpoint functionality coverage for objc.
- It declares source files, flags, executable/library settings, or linker extras consumed by shared LLDB API-test rules.

## Important APIs/Data Structures
- Build variables/rules: `OBJC_SOURCES := main.m`, `LD_EXTRAS := -framework Foundation`.
- Shared build-rule inclusion: `include Makefile.rules`.

## Control Flow
- The LLDB API test harness invokes make in this directory; local variables select fixture inputs before `Makefile.rules` handles compilation and linking.

## Dependencies
- Depends on repository `Makefile.rules` plus each source, object, framework, or dylib named in the variable assignments.

## Integration Points
- Provides the build contract consumed by adjacent Python tests through `self.build()` or the standard API-test setup.

## Risks
- Linker, framework, or dynamic-loader settings are platform-sensitive.

## Test and Build Signals
- Build signal: the LLDB API test runner compiles the declared fixture via `Makefile.rules` without missing-source, flag, or link errors.
