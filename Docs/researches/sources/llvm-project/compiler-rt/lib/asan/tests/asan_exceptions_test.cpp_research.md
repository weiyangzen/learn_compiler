# Research: sources/llvm-project/compiler-rt/lib/asan/tests/asan_exceptions_test.cpp

## Purpose
This standalone regression test checks that ASan-instrumented C++ exception paths preserve object state and stack handling around a thrown `char` reference.

## Important APIs/Data Structures
The central type is `Action`, with `PrintString()` and `Throw()`. `Throw()` prints a message and throws its argument. `main()` prints the address of a local `Action` before, during, and after exception handling.

## Control Flow
`main()` constructs `Action`, calls `a.Throw('c')` inside a try block, catches `const char&`, then returns normally. The printed addresses provide a simple signal that the same object remains addressable across unwinding.

## Dependencies
It depends on C++ exceptions, `std::string`, `fprintf`, and the ASan-instrumented compiler/runtime used by the surrounding test harness.

## Integration Points
This file is not part of the main GTest source lists in the local CMake file; it is a focused executable-style test source for exception/unwinding behavior in the ASan test area.

## Risks
Because validation is output-oriented rather than GTest assertions, harness expectations must match the prints. Optimizing away the important print in `Throw()` would weaken the original regression coverage.

## Test/Build Signals
The useful signal is successful execution with the three address prints and no ASan false positive during throw/catch unwinding.
