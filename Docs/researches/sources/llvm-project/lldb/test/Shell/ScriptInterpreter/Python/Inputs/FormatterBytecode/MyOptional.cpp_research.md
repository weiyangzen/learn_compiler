# Research: sources/llvm-project/lldb/test/Shell/ScriptInterpreter/Python/Inputs/FormatterBytecode/MyOptional.cpp

## Purpose
This C++ fixture defines a tiny `llvm::Optional`-like template for testing LLDB Python formatter bytecode. It gives the formatter predictable fields named `Storage`, `value`, and `hasVal`.

## Important APIs/Data Structures
`MyOptionalStorage<T>` contains `T value` and `bool hasVal`. `MyOptional<T>` embeds `MyOptionalStorage<T>` and overloads `operator*`. `stop()` provides a breakpoint anchor.

## Control Flow
`main` creates an empty optional `x` and an engaged optional `y = 42`, calls `stop`, then returns `*y`. Tests stop at the comment location and inspect formatter behavior for both optional states.

## Dependencies
The file depends only on a C++ compiler and LLDB debug info for templates, fields, and local variables. No standard library optional implementation is involved.

## Integration Points
It integrates with `formatter.py`, which registers synthetic and summary providers for `MyOptional<...>`. The field names and template argument layout are the formatter contract.

## Risks
Changing field names or storage nesting will invalidate formatter bytecode. Optimizing away locals would reduce debugger visibility, so tests should compile with suitable debug/no-optimization flags.

## Test and Build Signals
Expected signals are successful compilation, breakpoint resolution at `stop`, and LLDB showing one optional as empty and the other as holding `42` through the custom formatter.
