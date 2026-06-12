# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-structured-binding.cpp

## Purpose
This test validates `modernize-use-structured-binding` transformations for pair-like decompositions in C++17 and C++20 modes.

## Important APIs/Data Structures
The source uses `std::pair`, `std::tuple`, `std::tie`, `std::unordered_map`, a `TestClass`, custom pair-like aggregates with `first` and `second`, const/reference/pointer fields, static fields, macros, and helper templates `getPair`, `getTuple`, and `MarkUsed`.

## Control Flow
Cases cover direct variable decomposition after initialization, range-for loop variables, `std::tie` assignment, custom pair-like types, map iteration, nested pairs, alias types, references to original objects, and conditional initializers. Negative cases ensure no rewrite when the original pair is reused, declarations have incompatible qualifiers, code is macro-generated, direct aggregate initialization is used, templates are dependent, fields are static/private/extra, or assignments are not declarations.

## Dependencies
Two RUN lines invoke `%check_clang_tidy`: C++20-or-later with extra `CPP20ORLATER` checks and C++17. The include path points to `Inputs/use-structured-binding`.

## Integration Points
The test links AST pattern matching, lifetime/reference preservation, structured binding spelling, removal of redundant declarations, range-for rewriting, and standard-version rules for lambda captures of structured bindings.

## Risks
Incorrect rewrites can change constness, references, field access order, object lifetime, shadowing, or lambda capture behavior. Removing declarations is also formatting-sensitive.

## Test/Build Signals
`CHECK-MESSAGES`, `CHECK-FIXES`, and `CHECK-NEXT` validate diagnostics, replacement text, and deletion of obsolete declarations. C++20-only suffixes signal version-sensitive support.
