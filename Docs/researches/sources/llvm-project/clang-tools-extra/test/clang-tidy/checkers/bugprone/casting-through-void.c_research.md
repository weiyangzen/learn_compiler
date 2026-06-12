# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/casting-through-void.c

## Purpose
This C-mode test proves that `bugprone-casting-through-void` does not warn for C-style casts through `void *` in C source, where this idiom has different language expectations than in C++.

## Important APIs/Data Structures
The file declares a global `double d` and a `normal_test` function containing casts from `double *` and `int *` through `void *` to other pointer types.

## Control Flow
There is no meaningful runtime control flow. The entire file is a compact diagnostic-silence fixture.

## Dependencies
It depends on the `clang-tidy` command and `FileCheck`, not on project headers or libraries.

## Integration Points
The file integrates with the check's language-mode guard. It ensures the checker distinguishes C from C++ even for syntactically similar cast chains.

## Risks
If the checker ignores language mode, this file would start producing warnings and fail `CHECK-NOT`. If diagnostics are emitted to stderr in a changed format, FileCheck would also catch it.

## Test/Build Signals
The `RUN` line invokes `clang-tidy -checks='-*,bugprone-casting-through-void' %s -- -std=c99` and pipes output to `FileCheck --allow-empty`; `CHECK-NOT: warning:` is the key signal.
