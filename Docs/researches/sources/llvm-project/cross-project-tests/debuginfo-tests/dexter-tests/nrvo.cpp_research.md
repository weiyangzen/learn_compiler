# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter-tests/nrvo.cpp

## Purpose
Windows dbgeng version of the NRVO result-object debug-info test.

## Important APIs/Data Structures
Defines `string`/`string2`, `get_string`, `get_string2`, and Dexter watches `result.i`.

## Control Flow
`main` calls both functions; Dexter checks result object fields at return labels.

## Dependencies
Depends on clang/clang-cl as specified by RUN lines, Dexter, the requested debugger feature such as LLDB or dbgeng, and platform gates in comments.

## Integration Points
Integrates compiler-generated debug info with an end-to-end debugger session driven by Dexter expectations.

## Risks
Debugger availability, optimizer behavior, and platform-specific debug formats can make the observed variable locations fragile.

## Test/Build Signals
RUN builds with `clang_cl /Z7 /Zi` and requires dbgeng 10.19041.
