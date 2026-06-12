# Research: sources/llvm-project/compiler-rt/test/safestack/overflow.c

## Purpose
This file is a SafeStack test/configuration unit for `overflow`. Its own leading comment states: Test that buffer overflows on the unsafe stack do not affect variables on the safe stack.

## Important APIs/Data Structures
The file defines functions `__attribute__`, `main`.

## Control Flow
Execution starts in `main`, with helper functions such as `__attribute__` shaping setup or callbacks. The primary lit command is `%clang_safestack %s -o %t`

## Dependencies
requires `stable-runtime`.

## Integration Points
Integrates through lit RUN lines that compile and execute the test under the SafeStack runtime; representative commands: `%clang_safestack %s -o %t`, `%run %t`, `%clang_safestack -fsanitize-minimal-runtime %s -o %t`. Success is generally a zero exit status unless the RUN line uses `not` or explicit FileCheck patterns.

## Risks
platform feature gating must stay aligned with the APIs exercised here

## Test/Build Signals
RUN directives: 8; first is `%clang_safestack %s -o %t` REQUIRES: stable-runtime
