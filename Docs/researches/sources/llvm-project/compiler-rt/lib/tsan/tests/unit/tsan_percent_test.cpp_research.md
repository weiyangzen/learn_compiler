# Research: sources/llvm-project/compiler-rt/lib/tsan/tests/unit/tsan_percent_test.cpp

## Purpose
This file tests percentage arithmetic used by TSan adaptive delay logic.

## Important APIs/data structures
It uses the percent type from `tsan_adaptive_delay.h` and tests construction from percent values and ratios, comparisons, subtraction, division, and randomized checks.

## Control flow
Each test constructs percentage values, applies arithmetic/comparison operations, and checks expected normalized results. The random check samples many ratios to validate invariants.

## Dependencies
It depends on `tsan_adaptive_delay.h` and gtest.

## Integration points
Adaptive delay logic uses these percentage calculations to tune runtime behavior. Correct arithmetic prevents skewed delay decisions.

## Risks
Integer rounding can produce subtle boundary errors. Randomized tests need deterministic enough behavior for repeatable unit runs.

## Test/build signals
Passing percent tests indicates ratio conversion and arithmetic are stable.
