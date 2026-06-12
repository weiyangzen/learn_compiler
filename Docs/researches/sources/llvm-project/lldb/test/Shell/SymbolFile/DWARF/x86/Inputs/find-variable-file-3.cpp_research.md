# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/Inputs/find-variable-file-3.cpp

## Purpose
This fixture intentionally contains no target variable, providing a negative source file for variable lookup tests.

## Important APIs/Data Structures
It defines only `void f() {}` and a comment stating no variable should exist in this file.

## Control Flow
The only executable body is an empty function.

## Dependencies
It depends on a consuming C++ compilation/test harness.

## Integration Points
The file helps LLDB tests verify that source-file-constrained variable searches do not return matches from unrelated files.

## Risks
Adding even a helper variable would invalidate the fixture's purpose. Inlining or dead-stripping settings in consuming tests may affect whether `f` appears, but variable absence is the core signal.

## Test and Build Signals
No local RUN lines exist; consuming tests should report no variable match for this file.
