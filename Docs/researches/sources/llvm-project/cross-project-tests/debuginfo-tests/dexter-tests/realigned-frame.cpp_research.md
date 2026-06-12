# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter-tests/realigned-frame.cpp

## Purpose
Windows dbgeng regression for variables in a realigned stack frame.

## Important APIs/Data Structures
Defines `Foo::foo`, aligned local `force_alignment`, `Foo::bar`, and Dexter frame watches.

## Control Flow
`foo` creates locals including a 32-byte-aligned double and calls `bar`; Dexter stops in `bar` and checks caller-frame locals.

## Dependencies
Depends on clang/clang-cl as specified by RUN lines, Dexter, the requested debugger feature such as LLDB or dbgeng, and platform gates in comments.

## Integration Points
Integrates compiler-generated debug info with an end-to-end debugger session driven by Dexter expectations.

## Risks
Debugger availability, optimizer behavior, and platform-specific debug formats can make the observed variable locations fragile.

## Test/Build Signals
RUN builds with `clang_cl /Z7 /Zi`; Dexter expects `a`, `b`, and `force_alignment` in `Foo::foo`.
