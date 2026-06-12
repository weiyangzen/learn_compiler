# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/replace-random-shuffle.cpp

## Purpose
This file tests `modernize-replace-random-shuffle`, which replaces removed `std::random_shuffle` calls with `std::shuffle` and a generated random engine.

## Important APIs/Data Structures
The test defines minimal `std::random_shuffle` and `std::shuffle` declarations, a vector iterator fixture, and a `myrandom` callback. It expects insertion of `<random>` and replacement with `std::mt19937(std::random_device()())`.

## Control Flow
Inside `main`, both qualified and unqualified calls are tested with two arguments and with a third random function argument. Two-argument calls produce the ordinary replacement warning; three-argument calls warn that an alternative random mechanism is needed.

## Dependencies
The file includes `<vector>` and depends on the checker's include insertion for `<random>`. It provides local declarations to avoid relying on the full standard library implementation.

## Integration Points
It exercises call expression matching, namespace qualification preservation, include insertion, and fix-it generation for both qualified and unqualified calls. It also verifies the diagnostic wording for callback overloads.

## Risks
Incorrect qualification can produce `std::shuffle` where unqualified lookup was expected, or vice versa. Replacing a custom random callback with a default engine may change semantics, so the warning wording and fix behavior must remain deliberate.

## Test/Build Signals
The `RUN` line invokes `%check_clang_tidy %s modernize-replace-random-shuffle %t`. `CHECK-FIXES` expects `#include <random>` and rewritten `shuffle` calls with a generated `std::mt19937` engine.
