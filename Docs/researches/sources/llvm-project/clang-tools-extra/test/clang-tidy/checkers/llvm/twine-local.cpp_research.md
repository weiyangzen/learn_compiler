# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/llvm/twine-local.cpp

## Purpose
This regression test validates llvm-twine-local diagnostics for local Twine objects whose temporary-backed storage can create lifetime hazards.

## Important APIs/Data Structures
- Checker under test: `llvm-twine-local`.
- Top-level execution is defined by file-local `RUN` comments.
- Namespaces modeled: `llvm`.
- Types modeled: `Twine`.
- Callable declarations/examples include: `Twine`, `foo`, `bar`, `main`.
- Expected diagnostics are encoded with 18 `CHECK-MESSAGES` marker(s).
- Expected fixes are encoded with 9 `CHECK-FIXES` marker(s).
Representative expectations:
- `CHECK-MESSAGES: :[[@LINE-1]]:14: warning: twine variables are prone to use-after-free bugs`
- `CHECK-MESSAGES: note: FIX-IT applied suggested code changes`
- `CHECK-FIXES: static std::string Moo = (Twine("bark") + "bah").str();`

## Control Flow
- Lit executes the `RUN` pipeline, then `%check_clang_tidy`, `clang-tidy`, or FileCheck-compatible assertions validate the checker result.
- The source alternates compact trigger examples with positive and negative expectations so the checker behavior is exercised in source order.

## Dependencies
- Depends on LLVM lit substitutions such as `%s`, `%t`, and usually `%check_clang_tidy`; FileCheck-style comments provide the oracle.

## Integration Points
- Integrated as a clang-tools-extra lit regression test for `llvm-twine-local`.
- Diagnostic integration is checked through `CHECK-MESSAGES` line and text patterns.
- Fix-it integration is checked by matching rewritten output against `CHECK-FIXES` patterns.
- Note output is part of the integration contract, usually tying a warning to a declaration or source expression.

## Risks
- Relative line markers such as `[[ @LINE ]]` are sensitive to moving examples or expectations.
- Fix checks are whitespace- and token-sensitive, especially around qualifiers, namespaces, macros, and comments.
- Namespace spelling, nesting, attributes, and closing comments are part of the expected behavior.

## Test/Build Signals
- Primary `RUN` signal: `%check_clang_tidy %s llvm-twine-local %t`.
- FileCheck signal includes 18 diagnostic marker(s), 9 fix marker(s), 9 note-related marker(s).
- Local size signal: 65 source line(s).
