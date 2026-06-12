# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/google/runtime-int-std.cpp

## Purpose
This regression test checks google-runtime-int integer-width diagnostics and replacement names under the file-specific language mode and configuration.

## Important APIs/Data Structures
- Checker under test: `google-runtime-int`.
- Top-level execution is defined by file-local `RUN` comments.
- Macros modeled: `l`.
- Callable declarations/examples include: `a`, `b`, `tmpl`, `bar`.
- Expected diagnostics are encoded with 17 `CHECK-MESSAGES` marker(s).
Representative expectations:
- `CHECK-MESSAGES: [[@LINE-1]]:1: warning: consider replacing 'long' with 'std::int{{..}}_t'`
- `CHECK-MESSAGES: [[@LINE-1]]:1: warning: consider replacing 'long' with 'std::int{{..}}_t'`
- `CHECK-MESSAGES: [[@LINE-2]]:8: warning: consider replacing 'long' with 'std::int{{..}}_t'`

## Control Flow
- Lit executes the `RUN` pipeline, then `%check_clang_tidy`, `clang-tidy`, or FileCheck-compatible assertions validate the checker result.
- The source alternates compact trigger examples with positive and negative expectations so the checker behavior is exercised in source order.

## Dependencies
- Depends on LLVM lit substitutions such as `%s`, `%t`, and usually `%check_clang_tidy`; FileCheck-style comments provide the oracle.
- Important command options: `-config`.

## Integration Points
- Integrated as a clang-tools-extra lit regression test for `google-runtime-int`.
- Diagnostic integration is checked through `CHECK-MESSAGES` line and text patterns.

## Risks
- Relative line markers such as `[[ @LINE ]]` are sensitive to moving examples or expectations.
- Macro examples cover source-location behavior; simplifying them can remove important coverage.
- Template cases can vary with language mode and delayed-template-parsing settings.

## Test/Build Signals
- Primary `RUN` signal: `%check_clang_tidy %s google-runtime-int %t -- \` `-config='{CheckOptions: { \` plus 4 more `RUN` line(s).
- FileCheck signal includes 17 diagnostic marker(s).
- Local size signal: 58 source line(s).
