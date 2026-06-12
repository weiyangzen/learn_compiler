# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/redundant-void-arg.cpp

## Purpose
This is the comprehensive C++ regression test for `modernize-redundant-void-arg`. It checks that explicit `void` empty parameter lists are removed in functions, methods, constructors, destructors, lambdas, operators, casts, typedefs, and function pointer types.

## Important APIs/Data Structures
The file uses free functions, `extern "C"` declarations, class `gronk`, member function pointers, function pointer typedefs and aliases, cast expressions to function pointer types, lambdas, templates, macros, and macro-return-type wrappers. The important syntax is nested declarator structure around `(void)`.

## Control Flow
The single clang-tidy run walks a long sequence of positive and negative examples. `CHECK-MESSAGES` verifies each redundant-void location, while `CHECK-FIXES` verifies that only the `void` token or token span is removed and that intentionally odd whitespace remains stable.

## Dependencies
The file includes `<cstddef>` for `NULL` compatibility and otherwise provides its own declarations. It depends on the C++ parser, macro expansion tracking, and FileCheck fix matching.

## Integration Points
It exercises the checker through declarations, definitions, member declarations, out-of-line definitions, pointer-to-member types, lambdas in macros, function-style macro wrappers, template instantiations, and casts. This makes it a central integration test for source-range handling in the modernize checker.

## Risks
Nested declarators and macro expansions are the highest-risk areas because removing `void` in the wrong location can change a return type, function pointer type, or macro body. Another risk is over-triggering on `return_t(void)` style macro return types, where only the function parameter list should be modernized.

## Test/Build Signals
The `RUN` line is `%check_clang_tidy %s modernize-redundant-void-arg %t`. Passing requires numerous warning locations and fix-it forms, including whitespace-preservation checks with regular expressions.
