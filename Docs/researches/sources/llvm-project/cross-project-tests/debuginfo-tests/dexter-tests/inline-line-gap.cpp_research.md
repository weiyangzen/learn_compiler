# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter-tests/inline-line-gap.cpp

## Purpose
Windows dbgeng regression for inline frame display when inlined code has an early noreturn exit and line-table gap.

## Important APIs/Data Structures
Uses volatile flags, `inlineCrashFrame`, `callerOfInlineCrashFrame`, `abort`, and Dexter expected frame stack.

## Control Flow
`main` calls a function that inlines `inlineCrashFrame`; the true branch calls `abort` at the stop label, and Dexter verifies inline/caller/main frames.

## Dependencies
Depends on clang/clang-cl as specified by RUN lines, Dexter, the requested debugger feature such as LLDB or dbgeng, and platform gates in comments.

## Integration Points
Integrates compiler-generated debug info with an end-to-end debugger session driven by Dexter expectations.

## Risks
Debugger availability, optimizer behavior, and platform-specific debug formats can make the observed variable locations fragile.

## Test/Build Signals
RUN builds at `/Od` and `/O2` with CodeView debug info and checks dbgeng frames.
