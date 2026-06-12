# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter-tests/asan.c

## Purpose
Checks debugger visibility of a by-value struct argument in an AddressSanitizer C build.

## Important APIs/Data Structures
Defines `struct S` with an int array, function `f(struct S, unsigned)`, and watches `s.a` elements.

## Control Flow
`main` initializes the struct and calls `f`; Dexter stops inside `f` to inspect array elements from the copied argument.

## Dependencies
Depends on clang/clang-cl as specified by RUN lines, Dexter, the requested debugger feature such as LLDB or dbgeng, and platform gates in comments.

## Integration Points
Integrates compiler-generated debug info with an end-to-end debugger session driven by Dexter expectations.

## Risks
Debugger availability, optimizer behavior, and platform-specific debug formats can make the observed variable locations fragile.

## Test/Build Signals
RUN builds C with ASan, blocks, and LLDB debug info; Dexter expects `s.a[0]`, `s.a[1]`, and `s.a[7]` values.
