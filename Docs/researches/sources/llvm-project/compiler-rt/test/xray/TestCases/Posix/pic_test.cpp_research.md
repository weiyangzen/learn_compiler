# Research: sources/llvm-project/compiler-rt/test/xray/TestCases/Posix/pic_test.cpp

## Purpose
Checks XRay basic logging in a PIC/PIE executable built with section garbage collection.

## Important APIs/Data Structures
Uses always-instrumented functions and runtime basic logging with `xray_mode=xray-basic`.

## Control Flow
The binary is built with function/data sections, PIC/PIE, and linker GC, then run with pre-main patching to ensure instrumented code still logs.

## Dependencies
Depends on compiler-rt XRay runtime headers, clang XRay instrumentation flags, lit substitutions, FileCheck, and POSIX or C++ runtime facilities named in the source.

## Integration Points
Integrates clang-emitted XRay sleds, compiler-rt runtime mode/patching behavior, and lit/FileCheck validation for POSIX targets.

## Risks
Linker section GC can accidentally discard metadata; this test catches functional breakage but not detailed map contents.

## Test/Build Signals
RUN compiles with `-ffunction-sections -fdata-sections -fpic -fpie -Wl,--gc-sections` and checks log output.
