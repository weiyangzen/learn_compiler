# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/make-unique.cpp

## Purpose
This is the main `modernize-make-unique` regression test. It verifies conversion from `std::unique_ptr<T>(new T(...))`, reset, assignment, and related patterns to `std::make_unique<T>(...)` in C++14-or-later.

## Important APIs/Data Structures
- RUN uses `%check_clang_tidy -std=c++14-or-later` and includes `Inputs/smart-ptr`.
- Fixture types include base/derived classes, aggregate pairs, custom vectors, anonymous-namespace types, aliases, derived unique pointer types, templates, and C-style structs.
- Patterns include returns, local initialization, `auto`, function arguments, placement new, arrays, aliases, whitespace, nesting, reset, macro expansions, and templates.
- `CHECK-FIXES` expects `<memory>` insertion.

## Control Flow
The file starts with basic conversions, then covers constructor argument preservation, inaccessible constructor exclusions, initialization forms, aliases, formatting, nested expressions, reset and assignment, macro contexts, custom derived smart pointer classes, templates, and struct spelling. The check must rewrite only safe ownership patterns and preserve initialization semantics.

## Dependencies
It includes `Inputs/smart-ptr/unique_ptr.h` and `<vector>`. The local fixture header models `std::unique_ptr` without relying on full standard library implementation details.

## Integration Points
This integrates make-unique with AST matching, type equivalence, alias handling, include insertion, initialization analysis, access checks, macro handling, template instantiation, and fix-it formatting.

## Risks
Unsafe rewrites can alter default initialization, array allocation, placement new behavior, base/derived ownership, or access-control behavior. Fix-it formatting around aliases, nested expressions, and macros is also fragile.

## Test/Build Signals
The C++14-or-later `%check_clang_tidy` run must match all expected warnings/fixes and leave explicitly excluded patterns unchanged.
