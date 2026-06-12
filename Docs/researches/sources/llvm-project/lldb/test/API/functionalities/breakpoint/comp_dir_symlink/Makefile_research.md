# Research: sources/llvm-project/lldb/test/API/functionalities/breakpoint/comp_dir_symlink/Makefile

## Purpose
- This Makefile configures the local build fixture for LLDB breakpoint functionality coverage for comp dir symlink.
- It declares source files, flags, executable/library settings, or linker extras consumed by shared LLDB API-test rules.

## Important APIs/Data Structures
- Build variables/rules: `CXX_SOURCES := relative.cpp`, `EXE := CompDirSymLink`.
- Shared build-rule inclusion: `include Makefile.rules`.

## Control Flow
- The LLDB API test harness invokes make in this directory; local variables select fixture inputs before `Makefile.rules` handles compilation and linking.

## Dependencies
- Depends on repository `Makefile.rules` plus each source, object, framework, or dylib named in the variable assignments.

## Integration Points
- Provides the build contract consumed by adjacent Python tests through `self.build()` or the standard API-test setup.

## Risks
- Incorrect variable names or source lists fail the build or silently exercise the wrong fixture.

## Test and Build Signals
- Build signal: the LLDB API test runner compiles the declared fixture via `Makefile.rules` without missing-source, flag, or link errors.
