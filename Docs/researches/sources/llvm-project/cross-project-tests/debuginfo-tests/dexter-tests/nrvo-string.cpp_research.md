# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter-tests/nrvo-string.cpp

## Purpose
Checks LLDB can inspect NRVO result objects, including after another function call, on non-Windows platforms.

## Important APIs/Data Structures
Defines lightweight `string`/`string2`, `get_string`, `get_string2`, `stop`, and Dexter watches `output.i`.

## Control Flow
`main` calls both functions; Dexter stops before returns and expects NRVO output fields 3 and 5.

## Dependencies
Depends on clang/clang-cl as specified by RUN lines, Dexter, the requested debugger feature such as LLDB or dbgeng, and platform gates in comments.

## Integration Points
Integrates compiler-generated debug info with an end-to-end debugger session driven by Dexter expectations.

## Risks
Debugger availability, optimizer behavior, and platform-specific debug formats can make the observed variable locations fragile.

## Test/Build Signals
RUN builds at `-O0` and `-O1` with `-glldb -fno-exceptions`.
