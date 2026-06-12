# Research: sources/llvm-project/bolt/test/runtime/X86/Inputs/exception3.cpp

## Purpose
This C++ fixture provides nested exception paths with multiple catch types for X86 runtime exception/splitting tests.

## Important APIs and Data Structures
It defines exception classes `ExcA` through `ExcG`, `foo(int)`, and `main()`. Inline `nop` blocks create stable code regions for BOLT to split or profile.

## Control Flow
Runtime first throws `ExcA`, catches it, rethrows through a catch-all, then calls `foo(argc)` and catches either `ExcC` or `ExcG` depending on arguments.

## Dependencies
It depends on C++ exceptions, stdio, and parent tests compiling it with desired optimization/profile options.

## Integration Points
It integrates with BOLT exception handling tests that need several landing pads and catch dispatch paths.

## Risks
Changing printed strings, exception classes, or `nop` spacing can break parent FileCheck and split-point assumptions.

## Test/Build Signals
Signals are parent-test runtime output such as `catch 2`, `catch 1`, `caught ExcC`, or `caught ExcG`.
