# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/tweaks/SwapIfBranchesTests.cpp

## Purpose
Tests `SwapIfBranches`, which negates an `if` condition and swaps braced then/else bodies.

## Important APIs/data structures
Uses `TWEAK_TEST(SwapIfBranches)`, `Context = Function`, availability macros, and `apply`.

## Control flow
The test compares rewritten `if/else` statements, including an error-tolerant condition, then checks availability over condition tokens, else tokens, body selections, lambda subexpressions, unbraced branches, and multi-if ranges.

## Dependencies
Depends on clang statement parsing, condition source ranges, clangd tweak infrastructure, and gtest/gmock.

## Integration points
Exercises statement-level selection, branch body replacement, condition negation, and function-context wrapping in `TweakTest`.

## Risks
The tweak must avoid activating on body-only selections or unbraced branches. Negation rendering and brace/body preservation are likely regression surfaces.

## Test/build signals
Gtest pass/fail verifies exact swapped branch output and selection gating.
