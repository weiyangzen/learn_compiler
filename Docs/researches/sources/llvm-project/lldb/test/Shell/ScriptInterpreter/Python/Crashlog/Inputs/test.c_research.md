# Research: sources/llvm-project/lldb/test/Shell/ScriptInterpreter/Python/Crashlog/Inputs/test.c

## Purpose
This file is a minimal crashing C program used by crashlog tests to produce or model a simple call stack. It intentionally dereferences a null pointer in `foo`.

## Important APIs/Data Structures
The only data structure is a local `int *` set to zero. Functions are `foo`, `bar`, and `main`, giving a predictable stack shape of `main -> bar -> foo`.

## Control Flow
`main` calls `bar`, `bar` calls `foo`, and `foo` writes through a null pointer. That write triggers a crash at a stable source location when compiled without transformations that remove the undefined behavior.

## Dependencies
The file depends only on the C compiler and runtime. Its usefulness depends on debug info preserving the three function names and line mappings for crashlog symbolication.

## Integration Points
Crashlog tests compile or reference this file to validate that LLDB can symbolize a faulting instruction and display the expected stack frames.

## Risks
Optimizers may exploit the undefined behavior if test flags change. Very aggressive inlining could also collapse the intended three-frame stack.

## Test and Build Signals
Good signals are successful compilation, a deterministic crash in `foo`, and crashlog output showing `foo`, `bar`, and `main` frames with source information.
