# Research: sources/llvm-project/lldb/test/API/functionalities/limit-debug-info/Makefile

## Purpose
- Build description for tests type completion and expression behavior when debug info is intentionally incomplete.
- It declares how the LLDB test harness should produce the local executable, shared library, stripped artifact, or app fixture used by the paired test.

## Important APIs/Data Structures
- Sets `CFLAGS_EXTRAS` to `$(LIMIT_DEBUG_INFO_FLAGS)`.
- Sets `LD_EXTRAS` to `-L. -lone -ltwo`.
- Sets `CXX_SOURCES` to `main.cpp`.
- Sets `ONE_CXXFLAGS` to `$(LIMIT_DEBUG_INFO_FLAGS)`.
- Sets `TWO_CXXFLAGS` to `$(LIMIT_DEBUG_INFO_FLAGS)`.
- Defines rule `a.out` with prerequisites/actions tied to `libone libtwo`.
- Defines rule `libone` with prerequisites/actions tied to ``.
- Defines rule `libtwo` with prerequisites/actions tied to `libone`.
- Includes make fragment `Makefile.rules`.

## Control Flow
- The LLDB test harness reads this Makefile before the Python test calls `self.build()`.
- Variables select source files, dynamic libraries, flags, or custom rules; included LLDB make fragments perform the actual compile/link steps.
- Custom targets such as `all`, hidden libraries, framework builds, or stripped outputs determine what artifacts exist before debugger commands run.

## Dependencies
- Includes make fragment `Makefile.rules`.
- Depends on LLDB test-suite make variables used in `sources/llvm-project/lldb/test/API/functionalities/limit-debug-info`.

## Integration Points
- Consumed by the paired `Test*.py` file through `self.build()`.
- Artifact names declared here must match names used by LLDB commands, `process load`, `dlopen`, symbol lookup, image list, or module-cache checks.
- Shared-library, strip, optimization, and framework rules shape the runtime state observed by LLDB.

## Risks
- Changing source variables or output names can silently desynchronize the Python test from produced artifacts.
- Platform-specific flags such as libdl, frameworks, no-pie, dsym suppression, or optimization level affect debugger-visible behavior.
- Custom hidden/stripped/shared-library targets are easy to break if default LLDB make conventions change.

## Test and Build Signals
- Declares the primary source files compiled for the fixture.
- Builds or names shared libraries used by dynamic-loader tests.
- Adds compiler flags that are semantically relevant to the test behavior.
