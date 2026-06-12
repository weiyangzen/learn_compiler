# Research: sources/llvm-project/bolt/test/runtime/Inputs/exceptions_split.cpp

## Purpose
This C++ input fixture provides nested exception and hot/cold behavior for BOLT runtime split-function tests.

## Important APIs and Data Structures
Important functions are `foo()`, `bar(int)`, `filter_only()`, and `main()`. The data flow uses `argc` to choose a short or long loop and whether nested throws occur.

## Control Flow
With no extra arguments the program runs many iterations and mostly exercises hot paths. With two arguments it takes paths that throw and print `catch 2` and `catch 1`, giving parent tests distinct profile and validation modes.

## Dependencies
It depends on C++ exception support, standard I/O, and parent tests supplying compile/profile commands.

## Integration Points
It integrates with BOLT function splitting and exception-handling tests as a reusable workload.

## Risks
Changing loop counts, printed text, or exception nesting can invalidate parent profile assumptions and FileCheck output.

## Test/Build Signals
Signals are defined by parent tests, typically successful BOLT splitting and preserved exception output under alternate arguments.
