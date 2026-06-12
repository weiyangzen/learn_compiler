# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/tests/sanitizer_nolibc_test_main.cpp

## Purpose
This file supplies the minimal entry point for the no-libc sanitizer_common companion executable.

## Important APIs/Data Structures
It defines `extern "C" void _start()` and calls `__sanitizer::internal__exit(0)` from `sanitizer_libc.h`.

## Control Flow
Program control enters `_start` directly, bypasses C/C++ runtime initialization, and immediately exits with status zero through the sanitizer internal syscall wrapper.

## Dependencies
It depends only on `sanitizer_common/sanitizer_libc.h` and low-level linker support for a custom entry point.

## Integration Points
This file is launched by `sanitizer_nolibc_test.cpp` to prove sanitizer_common can provide startup-critical primitives without libc.

## Risks
Because it skips normal runtime startup, adding globals with constructors or libc calls would undermine the test. It is target/build-system sensitive.

## Test/Build Signals
A successful companion process exit status is the build signal consumed by the main no-libc unit test.
