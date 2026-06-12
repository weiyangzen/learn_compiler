# Research: sources/llvm-project/lldb/test/API/functionalities/multiple-slides/Makefile

## Purpose
- Build description for tests image-list reporting for binaries with multiple load-address slides.
- It declares how the LLDB test harness should produce the local executable, shared library, stripped artifact, or app fixture used by the paired test.

## Important APIs/Data Structures
- Sets `C_SOURCES` to `main.c`.
- Sets `MAKE_DSYM` to `NO`.
- Defines rule `C_SOURCES` with prerequisites/actions tied to `= main.c`.
- Defines rule `MAKE_DSYM` with prerequisites/actions tied to `= NO`.
- Defines rule `main.o` with prerequisites/actions tied to `main.c`.
- Includes make fragment `Makefile.rules`.

## Control Flow
- The LLDB test harness reads this Makefile before the Python test calls `self.build()`.
- Variables select source files, dynamic libraries, flags, or custom rules; included LLDB make fragments perform the actual compile/link steps.
- Custom targets such as `all`, hidden libraries, framework builds, or stripped outputs determine what artifacts exist before debugger commands run.

## Dependencies
- Includes make fragment `Makefile.rules`.
- Depends on LLDB test-suite make variables used in `sources/llvm-project/lldb/test/API/functionalities/multiple-slides`.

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
