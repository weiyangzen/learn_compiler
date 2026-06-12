# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/not-null-terminated-result-strlen.c

## Purpose
This C test is a broad narrow-character coverage file for `bugprone-not-null-terminated-result` driven directly by `strlen()` expressions and string literal lengths.

## Important APIs and Data Structures
Important APIs include `memchr`, `strchr`, `memmove`, `memmove_s`, `strerror`, `strerror_s`, `strncmp`, and `strxfrm`. Data structures are fixed-size character arrays and call arguments containing `strlen(...)`, literals, and arithmetic around lengths.

## Control Flow
The control flow alternates bad and good examples. Bad searches omit the terminator from `memchr`, move/transform calls copy only the payload, and comparisons include the terminator in a bounded comparison length. Good examples use search APIs or length-plus-one/length-only forms as appropriate.

## Dependencies
It depends on `not-null-terminated-result-c.h`, Annex K macros, and check support for literal and expression-length reasoning.

## Integration Points
It integrates multiple library families into one checker regression file and verifies multi-line fix-its for transformed calls.

## Risks
Risks include off-by-one fixes, confusing copy-size and comparison-size semantics, and poor formatting preservation around multi-line calls.

## Test/Build Signals
Signals are `CHECK-MESSAGES` for every bad call and `CHECK-FIXES` changing calls to `strchr`, adding `+ 1`, removing `+ 1`, or expanding fixed arrays.
