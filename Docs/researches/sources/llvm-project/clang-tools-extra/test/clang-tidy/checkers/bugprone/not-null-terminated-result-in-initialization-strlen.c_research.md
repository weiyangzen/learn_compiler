# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/not-null-terminated-result-in-initialization-strlen.c

## Purpose
This C test covers `bugprone-not-null-terminated-result` when string lengths are first stored in local variables. It checks that the analysis connects `strlen()` initialization or assignment to later unsafe buffer and comparison calls.

## Important APIs and Data Structures
The important APIs are `strlen`, `memchr`, `strchr`, `strerror`, `strerror_s`, `strncmp`, and `strxfrm` from `not-null-terminated-result-c.h`. The test data is local `length` variables and fixed-size destination arrays.

## Control Flow
The test starts with a path-sensitive unknown-length example that should not warn, then exercises bad and good patterns. Bad calls use exactly `strlen(src)` where a null terminator is needed or `strlen(...) + 1` where comparison length is too long; expected fixes rewrite to safer calls or add one byte.

## Dependencies
It depends on the local C header fixture for function declarations and on clang-tidy's ability to trace simple variable initializers and assignments.

## Integration Points
It integrates the not-null-terminated-result checker with fix-it generation for local variables, destination array growth, and call argument rewrites.

## Risks
The main risks are over-aggressive propagation through unknown paths and incorrect fix-its when a named length expression spans lines or has a long identifier.

## Test/Build Signals
Signals are `%check_clang_tidy` success, warnings at the specified calls, and `CHECK-FIXES` proving `memchr` becomes `strchr`, destination arrays grow, and length arguments are adjusted.
