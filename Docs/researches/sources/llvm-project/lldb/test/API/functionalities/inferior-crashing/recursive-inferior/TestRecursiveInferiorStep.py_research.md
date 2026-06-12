# Research: sources/llvm-project/lldb/test/API/functionalities/inferior-crashing/recursive-inferior/TestRecursiveInferiorStep.py

## Purpose
Tests stepping behavior after a recursive inferior crash.

## Important APIs and Data Structures
`CrashingRecursiveInferiorStepTestCase` uses breakpoint helpers, `next`, expression evaluation, register readability checks, line-number lookup, and crash-thread validation.

## Control Flow
The tests stop before the recursive crash, step into the fault, verify crash state, and run platform-gated checks for stepping and expression use after the crash.

## Dependencies
Depends on the recursive Makefile and `main.c` fixture.

## Integration Points
Connects source-level stepping, recursive unwinding, crash handling, and post-crash expression/register access.

## Risks
Recursive unwinding without frame pointers and platform-specific post-segfault execution semantics can produce fragile behavior.

## Test and Build Signals
Passing means LLDB can step to the recursive crash and still provide expected post-stop services.
