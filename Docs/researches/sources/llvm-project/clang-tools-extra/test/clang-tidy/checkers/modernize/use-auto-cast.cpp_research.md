# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-auto-cast.cpp

## Purpose
This file tests `modernize-use-auto` for cast-based initializers with the default star-preserving behavior. It verifies that repeated type names in cast initializers are replaced by `auto`, while pointer/reference markers remain explicit.

## Important APIs/Data Structures
The fixtures include classes `A`, `B`, and `C`, built-in C++ casts, C-style and functional casts, XML-style cast macros, template cast helpers, member template casts, and a range-for check involving `StringRef`. The checker option under test is `MinTypeNameLength: 0`; `RemoveStars` is not enabled.

## Control Flow
The checker runs with RTTI and an include path for use-auto inputs. It expects diagnostics on declarations initialized with casts where the declared type duplicates the cast target, and it verifies fixes such as `auto *b1`, `const auto *b5`, and `auto &b2`.

## Dependencies
The test relies on compiler RTTI, the clang-tidy harness, and the fixture include path `%S/Inputs/use-auto`. Most declarations are local and avoid needing real library APIs.

## Integration Points
It exercises initializer analysis for all cast spellings, template cast functions, macro-assisted casts, multiple declarators, existing-auto suppression, and pointer/reference qualifier preservation. It is a central use-auto regression for cast expressions.

## Risks
The checker can change declarator meaning if it mishandles `const`, references, pointer-to-pointer types, or multiple declarators. Macro expansions and template casts are also risky because the written type may not be safely replaceable.

## Test/Build Signals
The `RUN` line invokes `%check_clang_tidy` with `modernize-use-auto.MinTypeNameLength: '0'` and `-frtti`. Passing requires warnings on cast initializers and fixes that preserve stars and ampersands.
