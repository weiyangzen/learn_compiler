# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/llvm/qualified-auto.cpp

## Purpose
This regression test validates llvm-qualified-auto suggestions that make pointer-valued auto declarations explicit with auto * or const auto *.

## Important APIs/Data Structures
- Checker under test: `llvm-qualified-auto`.
- Top-level execution is defined by file-local `RUN` comments.
- Callable declarations/examples include: `foo`.
- Expected diagnostics are encoded with 2 `CHECK-MESSAGES` marker(s).
- Expected fixes are encoded with 2 `CHECK-FIXES` marker(s).
Representative expectations:
- `CHECK-MESSAGES: :[[@LINE-1]]:3: warning: 'auto NakedPtr' can be declared as 'auto *NakedPtr'`
- `CHECK-FIXES: auto *NakedPtr = getIntPtr();`
- `CHECK-MESSAGES: :[[@LINE-1]]:3: warning: 'auto NakedConstPtr' can be declared as 'const auto *NakedConstPtr'`

## Control Flow
- Lit executes the `RUN` pipeline, then `%check_clang_tidy`, `clang-tidy`, or FileCheck-compatible assertions validate the checker result.
- The source alternates compact trigger examples with positive and negative expectations so the checker behavior is exercised in source order.

## Dependencies
- Depends on LLVM lit substitutions such as `%s`, `%t`, and usually `%check_clang_tidy`; FileCheck-style comments provide the oracle.

## Integration Points
- Integrated as a clang-tools-extra lit regression test for `llvm-qualified-auto`.
- Diagnostic integration is checked through `CHECK-MESSAGES` line and text patterns.
- Fix-it integration is checked by matching rewritten output against `CHECK-FIXES` patterns.

## Risks
- Relative line markers such as `[[ @LINE ]]` are sensitive to moving examples or expectations.
- Fix checks are whitespace- and token-sensitive, especially around qualifiers, namespaces, macros, and comments.

## Test/Build Signals
- Primary `RUN` signal: `%check_clang_tidy %s llvm-qualified-auto %t`.
- FileCheck signal includes 2 diagnostic marker(s), 2 fix marker(s).
- Local size signal: 21 source line(s).
