# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/llvm/formatv-string.cpp

## Purpose
This regression test validates llvm-formatv-string parsing of format strings, argument counts, replacement indexes, unused arguments, and configured additional format-like functions.

## Important APIs/Data Structures
- Checker under test: `llvm-formatv-string`.
- Top-level execution is defined by file-local `RUN` comments.
- Namespaces modeled: `llvm`.
- Callable declarations/examples include: `formatv`, `correct`, `too_few_args`, `too_many_args`, `mixed_indices`, `holes_in_indices`, `non_literal_format_string`, `bool_overload`, `invalid_index`.
- Expected diagnostics are encoded with 13 `CHECK-MESSAGES` marker(s).
Representative expectations:
- `CHECK-MESSAGES: :[[@LINE-1]]:17: warning: format string requires 1 argument, but 0 arguments were provided`
- `CHECK-MESSAGES: :[[@LINE-1]]:17: warning: format string requires 2 arguments, but 1 argument was provided`
- `CHECK-MESSAGES: :[[@LINE-1]]:17: warning: format string requires 3 arguments, but 2 arguments were provided`

## Control Flow
- Lit executes the `RUN` pipeline, then `%check_clang_tidy`, `clang-tidy`, or FileCheck-compatible assertions validate the checker result.
- The checker parses replacement fields in format strings and compares them with the provided argument list at each call site.

## Dependencies
- Depends on LLVM lit substitutions such as `%s`, `%t`, and usually `%check_clang_tidy`; FileCheck-style comments provide the oracle.

## Integration Points
- Integrated as a clang-tools-extra lit regression test for `llvm-formatv-string`.
- Diagnostic integration is checked through `CHECK-MESSAGES` line and text patterns.

## Risks
- Relative line markers such as `[[ @LINE ]]` are sensitive to moving examples or expectations.
- Template cases can vary with language mode and delayed-template-parsing settings.
- Namespace spelling, nesting, attributes, and closing comments are part of the expected behavior.

## Test/Build Signals
- Primary `RUN` signal: `%check_clang_tidy %s llvm-formatv-string %t`.
- FileCheck signal includes 13 diagnostic marker(s).
- Local size signal: 84 source line(s).
