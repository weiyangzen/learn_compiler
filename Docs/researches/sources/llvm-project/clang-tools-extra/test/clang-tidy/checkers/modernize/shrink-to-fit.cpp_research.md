# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/shrink-to-fit.cpp

## Purpose
This file tests `modernize-shrink-to-fit`, which recognizes the copy-and-swap idiom used to reduce a vector's capacity and replaces it with `shrink_to_fit()`.

## Important APIs/Data Structures
The primary API is `std::vector<T>(v).swap(v)` and equivalent forms on variables, references, pointers, class members, and template-dependent vectors. Macro-wrapped copy-and-swap is included as an edge case.

## Control Flow
Function `f`, member function `X::f`, templates `g` and `g2`, macro case `h`, and regression function `PR38315` provide positive and negative patterns. `CHECK-FIXES` verifies direct calls like `v.shrink_to_fit()` and preserves forms that should not be rewritten in dependent or unsafe contexts.

## Dependencies
The file includes `<vector>` and relies on the checker's understanding of the standard vector API. No runtime behavior is executed.

## Integration Points
It integrates AST matching for temporary construction and `.swap` calls with fix-it generation for object, reference, pointer, and member-access expressions. Macro coverage checks how source ranges behave when the idiom appears through a macro expansion.

## Risks
The checker can incorrectly rewrite swaps where the temporary type is not the same shrinkable container, or fail to preserve pointer/member access forms. Template-dependent cases are risky because the apparent type might not support `shrink_to_fit`.

## Test/Build Signals
The `RUN` line invokes `%check_clang_tidy %s modernize-shrink-to-fit %t`. Passing requires warnings and fixes for the marked idioms and no unexpected diagnostics for non-equivalent swaps.
