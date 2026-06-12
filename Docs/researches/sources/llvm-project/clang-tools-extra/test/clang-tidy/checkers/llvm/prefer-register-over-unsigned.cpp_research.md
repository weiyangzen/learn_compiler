# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/llvm/prefer-register-over-unsigned.cpp

## Purpose
This regression test validates llvm-prefer-register-over-unsigned for register-like unsigned locals and verifies negative cases where unsigned should remain unchanged.

## Important APIs/Data Structures
- Checker under test: `llvm-prefer-register-over-unsigned`.
- Top-level execution is defined by file-local `RUN` comments.
- Namespaces modeled: `llvm`.
- Types modeled: `Register`, `shouldn`, `RegisterLike`.
- Callable declarations/examples include: `unsigned`, `getReg`, `getRegLike`, `apply_1`, `apply_2`, `apply_3`, `done_1`, `done_2`, `done_3`, `do_nothing_1`, `do_nothing_2`, `do_nothing_3`.
- Expected diagnostics are encoded with 3 `CHECK-MESSAGES` marker(s).
- Expected fixes are encoded with 39 `CHECK-FIXES` marker(s).
Representative expectations:
- `CHECK-MESSAGES: :[[@LINE-1]]:12: warning: variable 'Reg1' declared as 'unsigned int'; use 'llvm::Register' instead [llvm-prefer-register-over-unsigned]`
- `CHECK-FIXES: void apply_1() {`
- `CHECK-FIXES-NEXT: llvm::Register Reg1 = getReg();`

## Control Flow
- Lit executes the `RUN` pipeline, then `%check_clang_tidy`, `clang-tidy`, or FileCheck-compatible assertions validate the checker result.
- The source alternates compact trigger examples with positive and negative expectations so the checker behavior is exercised in source order.

## Dependencies
- Depends on LLVM lit substitutions such as `%s`, `%t`, and usually `%check_clang_tidy`; FileCheck-style comments provide the oracle.

## Integration Points
- Integrated as a clang-tools-extra lit regression test for `llvm-prefer-register-over-unsigned`.
- Diagnostic integration is checked through `CHECK-MESSAGES` line and text patterns.
- Fix-it integration is checked by matching rewritten output against `CHECK-FIXES` patterns.

## Risks
- Relative line markers such as `[[ @LINE ]]` are sensitive to moving examples or expectations.
- Fix checks are whitespace- and token-sensitive, especially around qualifiers, namespaces, macros, and comments.
- Namespace spelling, nesting, attributes, and closing comments are part of the expected behavior.

## Test/Build Signals
- Primary `RUN` signal: `%check_clang_tidy %s llvm-prefer-register-over-unsigned %t`.
- FileCheck signal includes 3 diagnostic marker(s), 39 fix marker(s).
- Local size signal: 143 source line(s).
