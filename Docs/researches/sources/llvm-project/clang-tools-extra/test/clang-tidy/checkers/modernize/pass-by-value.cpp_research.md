# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/pass-by-value.cpp

## Purpose
This file is the regression test for `modernize-pass-by-value`. It verifies that constructor parameters passed as `const T &` are rewritten to by-value parameters and moved into members when the type is movable and the initializer is a direct member initialization from the parameter.

## Important APIs/Data Structures
The test defines small fixture types such as `POD`, `Movable`, `NotMovable`, namespace-qualified movable types, template wrappers, and array-like helpers. The important API surface is constructor declarations/definitions, constructor initializer lists, `std::move` fix-its, macro-provided parameter spelling, and template class instantiations.

## Control Flow
`%check_clang_tidy` runs the checker with delayed template parsing disabled. The file then presents positive constructors, out-of-line definitions, namespace-qualified definitions, template constructors, and multi-parameter initializers. `CHECK-MESSAGES` anchors diagnostics at the parameter or constructor definition, while `CHECK-FIXES` verifies both signature changes and member initializer rewrites.

## Dependencies
The source is self-contained and depends on clang-tidy's test harness plus the compiler's semantic model for copy/move constructibility. It intentionally avoids including `<utility>` while still expecting the checker to emit `std::move` in fixes.

## Integration Points
It integrates with the modernize module through `modernize-pass-by-value`, with clang diagnostics through source locations, and with the fix-it verifier through rewritten constructors. The cases cover how the checker interacts with namespaces, macros, templates, default arguments, declaration/definition pairs, and initializer-list formatting.

## Risks
The main risks are false positives for non-movable or POD-like cases, edits inside macro expansions, missing updates on separated declarations, and malformed initializer lists when multiple parameters are present. Template and namespace cases are also sensitive because the diagnostic may be emitted at an instantiated location while the fix must modify the written source.

## Test/Build Signals
The `RUN` line invokes `%check_clang_tidy %s modernize-pass-by-value %t -- -- -fno-delayed-template-parsing`. Successful output requires every expected warning and fix-it to match the `CHECK-MESSAGES` and `CHECK-FIXES` comments.
