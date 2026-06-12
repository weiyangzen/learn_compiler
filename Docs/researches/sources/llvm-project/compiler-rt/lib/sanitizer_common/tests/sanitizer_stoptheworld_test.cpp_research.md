# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/tests/sanitizer_stoptheworld_test.cpp

## Purpose
This Linux-oriented test validates sanitizer stop-the-world thread suspension callbacks.

## Important APIs/Data Structures
It uses `StopTheWorld`, `SuspendedThreadsList`, callback argument structs with counters/flags, C++ threads, mutexes, and sanitizer platform guards.

## Control Flow
A simple test spawns incrementing threads, invokes `StopTheWorld`, and checks that the callback observes suspended threads while counters stop moving. The advanced test spawns a tree of threads and stops the world after a threshold. A death-style or conditional test validates behavior when the callback segfaults.

## Dependencies
The file depends on `sanitizer_stoptheworld.h`, sanitizer platform macros, C++ thread/mutex support, and GoogleTest.

## Integration Points
Stop-the-world is used by leak detection and other runtime scans that need a consistent view of thread stacks/registers.

## Risks
The tests are highly platform- and timing-sensitive. Thread creation races and callback signal behavior can differ by OS configuration, which is why some cases are conditionally enabled.

## Test/Build Signals
Passing indicates the runtime can suspend peer threads, enumerate suspended state to callbacks, resume execution, and handle the covered callback failure mode.
