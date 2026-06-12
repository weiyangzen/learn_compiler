# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/misc/confusable-identifiers.cpp

## Purpose
This regression test validates misc-confusable-identifiers detection for declarations whose names are visually confusable.

## Important APIs/Data Structures
- Checker under test: `misc-confusable-identifiers`.
- Top-level execution is defined by file-local `RUN` comments.
- Namespaces modeled: `ns`, `f7`, `f8`, `different_contexts`, `inner`, `same_template`, `f10`.
- Types modeled: `Foo`, `Test`, `S`, `Base0`, `Derived0`, `Base1`, `Derived1`, `Base2`, `Mid2`, `Derived2`.
- Callable declarations/examples include: `no`, `worry`, `f0`, `f1`, `f2`, `f3`, `f4`, `f5`, `f9`, `different_templates_1`, `different_templates_2`, `mO0`.
- Expected diagnostics are encoded with 32 `CHECK-MESSAGES` marker(s).
Representative expectations:
- `CHECK-MESSAGES: :[[#@LINE-1]]:5: warning: 'lO' is confusable with 'l0' [misc-confusable-identifiers]`
- `CHECK-MESSAGES: :[[#@LINE-3]]:5: note: other declaration found here`
- `CHECK-MESSAGES: :[[#@LINE-1]]:5: warning: 'll' is confusable with 'l1' [misc-confusable-identifiers]`

## Control Flow
- Lit executes the `RUN` pipeline, then `%check_clang_tidy`, `clang-tidy`, or FileCheck-compatible assertions validate the checker result.
- The source alternates compact trigger examples with positive and negative expectations so the checker behavior is exercised in source order.

## Dependencies
- Depends on LLVM lit substitutions such as `%s`, `%t`, and usually `%check_clang_tidy`; FileCheck-style comments provide the oracle.

## Integration Points
- Integrated as a clang-tools-extra lit regression test for `misc-confusable-identifiers`.
- Diagnostic integration is checked through `CHECK-MESSAGES` line and text patterns.
- Note output is part of the integration contract, usually tying a warning to a declaration or source expression.

## Risks
- Relative line markers such as `[[ @LINE ]]` are sensitive to moving examples or expectations.
- Template cases can vary with language mode and delayed-template-parsing settings.
- Namespace spelling, nesting, attributes, and closing comments are part of the expected behavior.
- Identifier spelling may intentionally use visually similar characters; normalization edits would weaken coverage.

## Test/Build Signals
- Primary `RUN` signal: `%check_clang_tidy %s misc-confusable-identifiers %t`.
- FileCheck signal includes 32 diagnostic marker(s), 16 note-related marker(s).
- Local size signal: 164 source line(s).
