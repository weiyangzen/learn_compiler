# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter-tests/ctor.cpp

## Purpose
Ensures `this` is retrievable while stopped in a C++ constructor.

## Important APIs/Data Structures
Defines class `A` with fields `zero` and `data`, constructor label `ctor_start`, and a Dexter program-state watch on `*this`.

## Control Flow
`main` constructs `A`; Dexter stops at the constructor initializer/body line and checks `*this` is not irretrievable.

## Dependencies
Depends on clang/clang-cl as specified by RUN lines, Dexter, the requested debugger feature such as LLDB or dbgeng, and platform gates in comments.

## Integration Points
Integrates compiler-generated debug info with an end-to-end debugger session driven by Dexter expectations.

## Risks
Debugger availability, optimizer behavior, and platform-specific debug formats can make the observed variable locations fragile.

## Test/Build Signals
RUN builds `-O0 -glldb` and Dexter validates constructor frame state.
