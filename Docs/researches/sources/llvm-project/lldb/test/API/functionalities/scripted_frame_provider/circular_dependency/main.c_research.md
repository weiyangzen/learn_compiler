# Research: sources/llvm-project/lldb/test/API/functionalities/scripted_frame_provider/circular_dependency/main.c

## Purpose
Builds a simple `main -> foo -> bar -> baz` call stack for scripted frame provider command and circular-dependency tests.

## Important APIs and Data Structures
Declared includes are `stdio.h`. Important functions are `baz`, `bar`, `foo`, `main`. Important structs/classes are None declared directly.. Globals include no notable globals. Fixture markers include `break here`.

## Control Flow
At runtime the program follows the small source-level path exposed by its functions, then either stops at a source marker, triggers a deliberate crash/assertion/ptrauth fault, or exports symbols for the Python test to inspect.

## Dependencies
Dependencies are limited to the source-level includes, compiler support for the language features used, and LLDB test macros such as `LLDB_TEST_API` or `LLDB_DYLIB_EXPORT` where present. The visible include set is `stdio.h`.

## Integration Points
The file is compiled by the sibling Makefile and consumed by the paired Python API test as the inferior executable, shared library, or saved-core generator.

## Risks
Risks include optimizing away expected frames or locals, platform ABI differences, missing debug info, source-marker text drift, and deliberate crashes changing before LLDB can capture the intended state.

## Test and Build Signals
Signals are successful fixture compilation, expected breakpoint or crash stop, and paired API assertions that inspect frames, variables, exported symbols, or diagnostics.
