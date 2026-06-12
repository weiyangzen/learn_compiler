# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/google/runtime-float.cpp

## Purpose
This regression test checks google-runtime-float diagnostics for non-portable long double spelling across variables, typedefs, qualifiers, and member contexts.

## Important APIs/Data Structures
- Checker under test: `google-runtime-float`.
- Top-level execution is defined by file-local `RUN` comments.
- Types modeled: `S`.
- Macros modeled: `ldtype`.
- Callable declarations/examples include: `tmpl`, `h`.
- Expected diagnostics are encoded with 10 `CHECK-MESSAGES` marker(s).
Representative expectations:
- `CHECK-MESSAGES: :[[@LINE-1]]:1: warning: 'long double' type is not portable and should not be used [google-runtime-float]`
- `CHECK-MESSAGES: :[[@LINE-1]]:9: warning: 'long double' type is not portable and should not be used [google-runtime-float]`
- `CHECK-MESSAGES: :[[@LINE-1]]:1: warning: 'volatile long double' type is not portable and should not be used [google-runtime-float]`

## Control Flow
- Lit executes the `RUN` pipeline, then `%check_clang_tidy`, `clang-tidy`, or FileCheck-compatible assertions validate the checker result.
- The source alternates compact trigger examples with positive and negative expectations so the checker behavior is exercised in source order.

## Dependencies
- Depends on LLVM lit substitutions such as `%s`, `%t`, and usually `%check_clang_tidy`; FileCheck-style comments provide the oracle.

## Integration Points
- Integrated as a clang-tools-extra lit regression test for `google-runtime-float`.
- Diagnostic integration is checked through `CHECK-MESSAGES` line and text patterns.

## Risks
- Relative line markers such as `[[ @LINE ]]` are sensitive to moving examples or expectations.
- Macro examples cover source-location behavior; simplifying them can remove important coverage.
- Template cases can vary with language mode and delayed-template-parsing settings.

## Test/Build Signals
- Primary `RUN` signal: `%check_clang_tidy %s google-runtime-float %t`.
- FileCheck signal includes 10 diagnostic marker(s).
- Local size signal: 40 source line(s).
