# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-bool-literals-ignore-macros.cpp

## Purpose
This file tests `modernize-use-bool-literals` with `IgnoreMacros: true`. It verifies that ordinary integer-to-bool conversions are modernized while macro-origin integer literals are left untouched.

## Important APIs/Data Structures
The examples include bool variables, direct/list/copy initialization, C-style/functional/static casts to bool, macros `TRUE_MACRO`, `FALSE_MACRO`, and `MACRO_DEPENDENT_CAST`, constructor initializer lists, bool data members, function calls, assignments, returns, and ternary expressions.

## Control Flow
The checker runs with macro ignoring enabled. It emits diagnostics for written literals `0`, `1`, and `0x1LL` in bool contexts outside macros, while `CHECK-FIXES` confirms macro definitions and macro-dependent expressions remain unchanged.

## Dependencies
The file is self-contained and uses only C++ language constructs. It depends on source-location classification for macro expansions.

## Integration Points
It integrates bool conversion matching with macro filtering, class member initialization, function argument conversion, assignment, return, and conditional expression handling. It pairs with the non-ignore-macros test to prove option-specific behavior.

## Risks
The checker can either miss normal literals near macros or rewrite macro-origin tokens despite the option. Ternary expressions are also risky because both arms may need independent fixes while preserving expression type.

## Test/Build Signals
The `RUN` line configures `modernize-use-bool-literals.IgnoreMacros: true`. Passing requires diagnostics and fixes outside macro-origin code and no macro rewrites.
