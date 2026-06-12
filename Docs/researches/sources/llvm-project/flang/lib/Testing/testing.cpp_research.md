# Research: sources/llvm-project/flang/lib/Testing/testing.cpp

## Purpose
Implements a minimal assertion and summary framework for Flang tests that do not use GoogleTest.

## Important APIs/Data Structures
The `testing` namespace tracks static pass/failure counters and exposes helpers declared in `flang/Testing/testing.h`, including formatted failure reporting and `Complete()` for final status.

## Control Flow
Each assertion records pass/fail counts and prints detail on failure. `Complete()` emits a summary and returns an exit status suitable for a test executable.

## Dependencies
Depends on LLVM raw streams and C stdarg/stdio/stdlib. It is compiled into `NonGTestTesting` by the local CMake file.

## Integration Points
Integrated by non-GTest Flang unit tests and small executable tests that need lightweight diagnostics without the GTest runner.

## Risks
Risks include process-global counters making parallel/in-process reuse awkward, and formatting changes affecting expected test logs.

## Test/Build Signals
Build signal is `NonGTestTesting` linking. Test signal is non-GTest executables returning `Complete()` status and producing understandable failure output.
