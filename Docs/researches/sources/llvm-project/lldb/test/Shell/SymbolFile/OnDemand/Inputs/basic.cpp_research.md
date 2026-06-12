# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/OnDemand/Inputs/basic.cpp

## Purpose
Small C++ input fixture for on-demand symbol-file tests, providing a deterministic three-function call chain.

## Important APIs/Data Structures
Defines `bar(int,int)`, `foo(int,int)`, and `main(int,char**)`. The functions return simple arithmetic values and call each other in a direct chain.

## Control Flow
`main` calls `foo(33,78)`, and `foo` calls `bar(x,y)`, so a debugger can request symbols lazily as frames or functions are needed.

## Dependencies
Has no includes and depends only on the C++ compiler used by the parent shell test.

## Integration Points
Used by on-demand symbol loading tests to exercise function discovery, call relationships, and source-level lookup without unrelated constructs.

## Risks
Because it is intentionally tiny, changes to constants or function names can break parent tests that expect exact symbol names or return values.

## Test/Build Signals
There are no local RUN lines; build and checks are supplied by the parent test that includes this input.
