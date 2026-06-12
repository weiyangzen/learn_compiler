# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/random-generator-seed.c

## Purpose
This C test covers `bugprone-random-generator-seed` for `srand` calls with constant and disallowed seed sources.

## Important APIs and Data Structures
The important APIs are `srand`, typedef `time_t`, and `time(time_t *)`. The RUN-line option sets `DisallowedSeedTypes: 'some_type,time_t'`.

## Control Flow
Function `f` warns on `srand(1)`, `srand(a)` where `a` is a const integer initialized to 1, and `srand(time(&t))` because `time_t` is disallowed. Function `g` shows non-const user typedef and ordinary int variables that cannot be evaluated as constant and should remain quiet.

## Dependencies
It depends on C constant evaluation, typedef-name matching for disallowed seed types, and recognition of `srand`.

## Integration Points
It integrates random seed diagnostics with C typedefs and configurable seed-source type names.

## Risks
Risks include warning on non-constant variables that cannot be proven predictable or missing disallowed typedef-based seed sources.

## Test/Build Signals
Signals are three warnings in `f()` and no warnings in `g()`.
