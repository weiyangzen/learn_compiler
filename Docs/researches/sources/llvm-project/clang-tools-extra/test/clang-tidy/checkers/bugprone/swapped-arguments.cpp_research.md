# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/swapped-arguments.cpp

## Purpose
This fixture tests `bugprone-swapped-arguments`, which detects likely swapped adjacent function-call arguments based on paired implicit conversions.

## Important APIs/Data Structures
The file declares `F(int, double)`, `SomeFunction`, template `G`, and functions `funShortFloat`, `funFloatFloat`, `funBoolShort`, and `funBoolFloat`. Macros `M`, `N`, `APPLY`, `PARAMS`, and `CALL` exercise macro expansion and fix-it constraints.

## Control Flow
`G` and `foo` call APIs with `double` to integer and integer to floating conversions in suspicious order. The fixture expects fix-its outside unsafe macro contexts and no-warning cases for already-correct or same-type calls.

## Dependencies
The RUN line invokes `%check_clang_tidy %s bugprone-swapped-arguments %t`.

## Integration Points
It validates call-expression analysis, implicit-conversion pairing, template instantiation, macro argument rewriting, and suppression of fix-its when the call originates from an unsafe macro body.

## Risks
Name-based heuristics can be noisy. The check must avoid warnings when parameters are same-purpose, arguments are literals, or conversions make intent unclear.

## Test/Build Signals
Passing means only intentionally swapped call sites are reported by FileCheck.
