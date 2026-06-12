# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-constraints-first-greatergreater.cpp

## Purpose
This is a narrow regression test for `modernize-use-constraints`. It ensures the checker handles a synthesized `>>` token where the first closing greater-than belongs to an `enable_if` expression.

## Important APIs/Data Structures
The fixture is a template with a defaulted type parameter `typename = std::enable_if_t<T::some_value>`. The important syntax is nested template closing tokens in C++20 parsing.

## Control Flow
The checker runs in C++20-or-later mode with delayed template parsing disabled. The single function should be rewritten from an `enable_if_t` default template parameter into a trailing `requires T::some_value` clause.

## Dependencies
The file relies on standard-library name recognition for `std::enable_if_t` but does not include a header. It depends on Clang's token model for split or synthesized greater-than tokens.

## Integration Points
It integrates the use-constraints fix generator with token-boundary handling in nested template-argument lists. It complements the larger use-constraints suite by isolating this parser edge case.

## Risks
If the source range for `enable_if_t` includes the wrong `>` token, the fix can leave an extra `>` or delete too much. This is a small but high-value regression because template closing-token handling is easy to break.

## Test/Build Signals
The `RUN` line is `%check_clang_tidy -std=c++20-or-later %s modernize-use-constraints %t -- -- -fno-delayed-template-parsing`. Passing requires one warning and a fix to `void first_greatergreater_is_enable_if() requires T::some_value`.
