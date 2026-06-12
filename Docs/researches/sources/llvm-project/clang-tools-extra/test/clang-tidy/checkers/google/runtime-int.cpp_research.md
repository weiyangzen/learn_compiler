# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/google/runtime-int.cpp

## Purpose
This regression test checks google-runtime-int integer-width diagnostics and replacement names under the file-specific language mode and configuration.

## Important APIs/Data Structures
- Checker under test: `google-runtime-int`.
- Top-level execution is defined by file-local `RUN` comments.
- Types modeled: `some_value`, `A`, `B`.
- Macros modeled: `l`.
- Callable declarations/examples include: `a`, `b`, `tmpl`, `bar`, `p`, `qux`, `some_value`, `fff`, `myprintf`, `doprint_no_warning`, `myprintf_no_attribute`, `doprint_warning`.
- Expected diagnostics are encoded with 21 `CHECK-MESSAGES` marker(s).
Representative expectations:
- `CHECK-MESSAGES: [[@LINE-1]]:1: warning: consider replacing 'long' with 'int{{..}}'`
- `CHECK-MESSAGES: [[@LINE-1]]:1: warning: consider replacing 'long' with 'int{{..}}'`
- `CHECK-MESSAGES: [[@LINE-2]]:8: warning: consider replacing 'long' with 'int{{..}}'`

## Control Flow
- Lit executes the `RUN` pipeline, then `%check_clang_tidy`, `clang-tidy`, or FileCheck-compatible assertions validate the checker result.
- The source alternates compact trigger examples with positive and negative expectations so the checker behavior is exercised in source order.

## Dependencies
- Depends on LLVM lit substitutions such as `%s`, `%t`, and usually `%check_clang_tidy`; FileCheck-style comments provide the oracle.

## Integration Points
- Integrated as a clang-tools-extra lit regression test for `google-runtime-int`.
- Diagnostic integration is checked through `CHECK-MESSAGES` line and text patterns.

## Risks
- Relative line markers such as `[[ @LINE ]]` are sensitive to moving examples or expectations.
- Macro examples cover source-location behavior; simplifying them can remove important coverage.
- Template cases can vary with language mode and delayed-template-parsing settings.

## Test/Build Signals
- Primary `RUN` signal: `%check_clang_tidy %s google-runtime-int %t`.
- FileCheck signal includes 21 diagnostic marker(s).
- Local size signal: 93 source line(s).
