# Research: sources/llvm-project/lldb/test/Shell/Process/Inputs/true.c

## Purpose
This source is a tiny process fixture used by LLDB launch, environment, or exit-status tests.

## Important APIs/Data Structures
- Functions or entry points detected: `main`.

## Control Flow
- Execution starts in `main`, initializes deterministic local data, triggers the tested process/register/crash behavior, and then either exits normally or intentionally faults/traps.

## Dependencies
- A C/C++ compiler selected by the enclosing lit test

## Integration Points
- Integrated by process launch/attach/load tests that need predictable stdout, exit, fault, environment, or module-load behavior.

## Risks
- The fixture is small, but changes can still break sibling tests that rely on exact output, symbol names, or line locations.

## Test and Build Signals
- Primary signal is the sibling lit test that compiles, imports, or references this fixture; this input file generally has no embedded `RUN` lines.
- Build signal: the fixture should compile for the intended target with the flags supplied by the enclosing shell test.
