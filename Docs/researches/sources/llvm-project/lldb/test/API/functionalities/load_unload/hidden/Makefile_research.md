# Research: sources/llvm-project/lldb/test/API/functionalities/load_unload/hidden/Makefile

## Purpose
- Build description for tests LLDB load/unload commands and dynamic library module tracking.
- It declares how the LLDB test harness should produce the local executable, shared library, stripped artifact, or app fixture used by the paired test.

## Important APIs/Data Structures
- Sets `LIB_PREFIX` to `loadunload_`.
- Sets `DYLIB_NAME` to `$(LIB_PREFIX)d`.
- Sets `DYLIB_CXX_SOURCES` to `d.cpp`.
- Sets `DYLIB_ONLY` to `YES`.
- Defines rule `LIB_PREFIX` with prerequisites/actions tied to `= loadunload_`.
- Defines rule `DYLIB_NAME` with prerequisites/actions tied to `= $(LIB_PREFIX)d`.
- Defines rule `DYLIB_CXX_SOURCES` with prerequisites/actions tied to `= d.cpp`.
- Defines rule `DYLIB_ONLY` with prerequisites/actions tied to `= YES`.
- Includes make fragment `Makefile.rules`.

## Control Flow
- The LLDB test harness reads this Makefile before the Python test calls `self.build()`.
- Variables select source files, dynamic libraries, flags, or custom rules; included LLDB make fragments perform the actual compile/link steps.
- Custom targets such as `all`, hidden libraries, framework builds, or stripped outputs determine what artifacts exist before debugger commands run.

## Dependencies
- Includes make fragment `Makefile.rules`.
- Depends on LLDB test-suite make variables used in `sources/llvm-project/lldb/test/API/functionalities/load_unload/hidden`.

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
