# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter-tests/global-constant.cpp

## Purpose
Windows dbgeng test for debug info on global constants, static const members, and enum constants.

## Important APIs/Data Structures
Defines `TestPi`, `S::TestCharA`, `TestEnum`, and `useConst` to reference constants.

## Control Flow
`main` uses constants and stops at `ENUM_NEG`; Dexter watches global/static constants and checks `ENUM_POS` irretrievability.

## Dependencies
Depends on clang/clang-cl as specified by RUN lines, Dexter, the requested debugger feature such as LLDB or dbgeng, and platform gates in comments.

## Integration Points
Integrates compiler-generated debug info with an end-to-end debugger session driven by Dexter expectations.

## Risks
Debugger availability, optimizer behavior, and platform-specific debug formats can make the observed variable locations fragile.

## Test/Build Signals
RUN builds with `clang_cl /Z7 /Zi` and runs Dexter under dbgeng on Windows.
