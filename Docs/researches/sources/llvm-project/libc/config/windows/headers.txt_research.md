# Research: sources/llvm-project/libc/config/windows/headers.txt

## Purpose
Declares public headers for Windows LLVM libc.

## Important APIs/data structures
`TARGET_PUBLIC_HEADERS` includes ctype, string, inttypes, stdlib, errno, fenv, math, unistd, and wctype.

## Control flow
The file is a single unconditional CMake list assignment.

## Dependencies
Depends on the corresponding header targets and their compatibility with the Windows entrypoint list.

## Integration points
Defines the visible include surface for Windows builds.

## Risks
The presence of `unistd` on Windows may expose only a narrow compatibility subset. Headers and entrypoints must stay synchronized to avoid declarations without symbols.

## Test/build signals
Windows generated-header builds and compile tests including each public header are the primary signals.
