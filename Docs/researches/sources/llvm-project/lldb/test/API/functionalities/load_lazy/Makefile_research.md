# Research: sources/llvm-project/lldb/test/API/functionalities/load_lazy/Makefile

## Purpose
- Build description for tests process loading with lazy binding and dependent shared libraries.
- It declares how the LLDB test harness should produce the local executable, shared library, stripped artifact, or app fixture used by the paired test.

## Important APIs/Data Structures
- Sets `CXX_SOURCES` to `main.cpp`.
- Sets `USE_LIBDL` to `1`.
- Defines rule `CXX_SOURCES` with prerequisites/actions tied to `= main.cpp`.
- Defines rule `USE_LIBDL` with prerequisites/actions tied to `= 1`.
- Defines rule `all` with prerequisites/actions tied to `t2_0 t2_1 t1 a.out`.
- Defines rule `t1` with prerequisites/actions tied to `t2_0`.
- Defines rule `t2_0` with prerequisites/actions tied to ``.
- Defines rule `t2_1` with prerequisites/actions tied to ``.
- Includes make fragment `Makefile.rules`.

## Control Flow
- The LLDB test harness reads this Makefile before the Python test calls `self.build()`.
- Variables select source files, dynamic libraries, flags, or custom rules; included LLDB make fragments perform the actual compile/link steps.
- Custom targets such as `all`, hidden libraries, framework builds, or stripped outputs determine what artifacts exist before debugger commands run.

## Dependencies
- Includes make fragment `Makefile.rules`.
- Depends on LLDB test-suite make variables used in `sources/llvm-project/lldb/test/API/functionalities/load_lazy`.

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
- Requests libdl/dlopen support from the LLDB test make system.
