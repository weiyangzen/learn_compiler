# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-constraints.cpp

## Purpose
This is the main regression suite for `modernize-use-constraints`, which replaces supported `enable_if` SFINAE patterns with C++20 `requires` clauses.

## Important APIs/Data Structures
The file defines `Obj`, `ConsumeVariadic`, trait-like fixtures, class templates, constructors, macros, non-standard `enable_if`, and Boost-like `enable_if`. It covers `std::enable_if` and `std::enable_if_t` in return types, trailing return types, final non-type template parameters, and final nameless defaulted type parameters.

## Control Flow
The checker runs in C++20-or-later mode with delayed template parsing disabled. The file is organized into sections for return-type `enable_if`, trailing non-type template parameters, trailing type parameters, class member and constructor cases, comments/whitespace, macro conditions, negative unsupported forms, PR91872, and non-standard/Boost-like enable_if behavior.

## Dependencies
The file includes `<utility>` and otherwise defines the needed traits locally. It depends heavily on C++20 requires-clause parsing, template semantic analysis, and source range reconstruction.

## Integration Points
It integrates SFINAE pattern matching, condition extraction, parentheses insertion for non-primary expressions, return type replacement, template parameter removal, constructor initializer preservation, existing constraints, macros, custom enable_if signatures, and diagnostic note handling for macro expansions.

## Risks
This checker has high rewrite risk: deleting the wrong template parameter, misplacing `requires` around `const`, ref-qualifiers, `noexcept`, constructors, or initializer lists can break declarations. Expression formatting is also risky because some conditions need parentheses while simple primary expressions do not.

## Test/Build Signals
The `RUN` line uses `%check_clang_tidy -std=c++20-or-later %s modernize-use-constraints %t -- -- -fno-delayed-template-parsing`. Passing requires all section-specific `CHECK-MESSAGES` and `CHECK-FIXES` to match, while unsupported and Boost-style cases remain unchanged.
