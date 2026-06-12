# Research: sources/llvm-project/clang-tools-extra/clang-tidy/cppcoreguidelines/AvoidGotoCheck.cpp

## Purpose
Implements a C++ Core Guidelines warning for `goto` used for flow control, allowing only forward jumps out of nested loops.

## Important APIs/data structures
Defines `isForwardJumping` and `isInMacro`, option `IgnoreMacros`, and emits a primary diagnostic plus label note.

## Control flow
The matcher builds loop and nested-loop patterns, then binds gotos that are not allowed nested-loop forward exits. `check()` diagnoses the `goto` token and notes the target label.

## Dependencies
Uses AST matchers, source-location ordering, goto/label AST APIs, and clang-tidy option storage.

## Integration points
Registered as `cppcoreguidelines-avoid-goto` in the listed module.

## Risks
Indirect GNU gotos are explicitly not recognized, and source-location comparisons can be sensitive to macro expansions.

## Test/build signals
Tests should cover forward exits from nested loops, backward gotos, gotos outside nested loops, macros, label notes, and indirect goto exclusion if supported elsewhere.
