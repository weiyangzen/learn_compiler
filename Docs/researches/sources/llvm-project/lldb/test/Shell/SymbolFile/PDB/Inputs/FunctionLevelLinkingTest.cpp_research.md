# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/PDB/Inputs/FunctionLevelLinkingTest.cpp

## Purpose
Input fixture for function-level linking PDB tests.

## Important APIs/Data Structures
Defines `foo()` and `main()`, where `main` also calls `bar()` and `baz()` from the companion header.

## Control Flow
The parent test builds with function-level linking enabled so each function can be placed independently while debug records still map to the correct function symbols.

## Dependencies
Depends on `FunctionLevelLinkingTest.h` for `bar` and `baz`, and on parent compiler/linker flags.

## Integration Points
Supports tests that ensure LLDB handles PDB symbol records when functions are split into COMDATs or separately linked sections.

## Risks
Function removal or inlining can remove the intended function-level layout. Header inclusion must remain paired with this source.

## Test/Build Signals
No local RUN lines; parent tests inspect symbol layout and function records.
