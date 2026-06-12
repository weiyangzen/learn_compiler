# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/google/readability-namespace-comments-missing-nested-namespaces.cpp

## Purpose
This regression test exercises google-readability-namespace-comments for missing, incorrect, nested, inline, attributed, anonymous, macro-adjacent, and C++17 namespace closing comments.

## Important APIs/Data Structures
- Checker under test: `google-readability-namespace-comments`.
- Top-level execution is defined by file-local `RUN` comments.
- Namespaces modeled: `comments`, `n1::n2`, `n5::inline n6`, `n7::inline n8`, `n3::n4`, `comment`, `n9::inline n10`, `n9::n10`.
- Callable declarations/examples include: `f`.
- Expected diagnostics are encoded with 1 `CHECK-MESSAGES` marker(s).
Representative expectations:
- `CHECK-MESSAGES: :[[@LINE-1]]:2: warning: namespace 'n9::inline n10' ends with a comment that refers to a wrong namespace 'n9::n10' [google-readability-namespace-comments]`

## Control Flow
- Lit executes the `RUN` pipeline, then `%check_clang_tidy`, `clang-tidy`, or FileCheck-compatible assertions validate the checker result.
- The checker records namespace declaration start locations and validates each closing brace comment against the active namespace stack.

## Dependencies
- Depends on LLVM lit substitutions such as `%s`, `%t`, and usually `%check_clang_tidy`; FileCheck-style comments provide the oracle.
- Important command options: `-std=c++20-or-later`, `-config`.

## Integration Points
- Integrated as a clang-tools-extra lit regression test for `google-readability-namespace-comments`.
- Diagnostic integration is checked through `CHECK-MESSAGES` line and text patterns.

## Risks
- Relative line markers such as `[[ @LINE ]]` are sensitive to moving examples or expectations.
- Namespace spelling, nesting, attributes, and closing comments are part of the expected behavior.

## Test/Build Signals
- Primary `RUN` signal: `%check_clang_tidy %s google-readability-namespace-comments %t -std=c++20-or-later \` `'-config={CheckOptions: { \` plus 3 more `RUN` line(s).
- FileCheck signal includes 1 diagnostic marker(s).
- Local size signal: 32 source line(s).
