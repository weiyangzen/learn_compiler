# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/avoid-variadic-functions.cpp

## Purpose
This test validates `modernize-avoid-variadic-functions`, which discourages definitions of C-style variadic functions while permitting declarations, parameter packs, and `extern "C"` definitions.

## Important APIs/Data Structures
- `%check_clang_tidy %s modernize-avoid-variadic-functions %t` drives the check.
- Functions `f1`, `f2`, `f3`, `f4`, and `f5` plus member functions in `S` provide positive and negative cases.
- Template parameter pack `typename... Ts` represents the accepted modern alternative.

## Control Flow
The file first tests a free variadic definition, then a declaration-only case, then a variadic template, then member declarations and definitions, and finally C-linkage definitions. Only C++ definitions using `...` outside `extern "C"` should warn.

## Dependencies
There are no external headers or fixtures. The file relies only on clang-tidy lit infrastructure and C++ parsing.

## Integration Points
This test integrates the check with function declaration classification, definition detection, member functions, templates, and language linkage. It ensures modernization advice does not flag ABI-facing C functions.

## Risks
Potential regressions include warning on declarations that do not define a body, warning on parameter packs, or warning inside `extern "C"`. Another risk is missing inline member definitions.

## Test/Build Signals
The RUN line invokes `%check_clang_tidy` for `modernize-avoid-variadic-functions`. Passing requires warnings only on `f1` and `S::f1`.
