# Research: sources/llvm-project/bolt/test/runtime/X86/Inputs/exception4.cpp

## Purpose
This C++ fixture supplies loop-heavy exception behavior with cold `throw()` calls for X86 runtime splitting tests.

## Important APIs and Data Structures
It defines exception classes, `foo(int)`, `never_throws() throw()`, and `main()`. `never_throws` prints a cold-path string when `argc == 2`.

## Control Flow
The main loop executes nested try/catch blocks 1000 times, throws `ExcA`, rethrows an allocated int, and catches `ExcC` or `ExcG` from `foo(argc)`.

## Dependencies
It depends on C++ exceptions, stdio, and parent BOLT tests that collect profiles or split functions.

## Integration Points
It integrates cold outlining, exception table rewriting, and runtime validation workloads.

## Risks
The deprecated dynamic exception specification and cold-path prints are intentional; compiler mode changes could affect emitted EH metadata.

## Test/Build Signals
Signals are parent tests preserving expected catch output and BOLT handling outlined cold exception paths.
