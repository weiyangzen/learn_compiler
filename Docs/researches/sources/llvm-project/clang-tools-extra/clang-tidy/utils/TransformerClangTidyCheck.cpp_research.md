# Research: sources/llvm-project/clang-tools-extra/clang-tidy/utils/TransformerClangTidyCheck.cpp

## Purpose
`TransformerClangTidyCheck.cpp` implements a clang-tidy base class that adapts Clang Transformer rewrite rules into diagnostics and fix-its.

## Important APIs/data structures
- `TransformerClangTidyCheck` owns a `RewriteRuleWith<std::string>` and an `IncludeInserter`.
- `verifyRule()` asserts that every rule case has diagnostic metadata in debug builds.
- `escapeForDiagnostic()` doubles `%` characters so generated explanations are safe diagnostic text.
- `registerMatchers()` builds dynamic matchers from the rewrite rule.
- `check()` selects the matched rule case, evaluates edits and explanation, emits replacements/includes, and emits optional notes.

## Control flow
Constructors initialize include style and optionally set a rule. Matcher registration is skipped for empty rules. On each match, existing compiler errors suppress rewriting, the selected transformer case generates edits, and non-empty edits become one diagnostic at the first edit range plus fix-its for range replacements or include additions.

## Dependencies
The file depends on Clang Transformer internals, diagnostics, preprocessor registration, `IncludeInserter`, and LLVM `Expected` error handling.

## Integration points
Checks can subclass this base and provide a rewrite rule via constructor or `setRule()`. Transformer `AddInclude` edits are integrated with clang-tidy include insertion style.

## Risks
Rule metadata is required by assertion, and runtime edit/explanation failures are printed to stderr rather than diagnosed. Diagnostic explanations containing `%` must be escaped, which this file handles centrally. Include insertion depends on preprocessor registration.

## Test/build signals
Tests should cover rule matching, replacement fix-its, add-include edits, note emission, percent escaping in diagnostics, empty edits, and rule failures. Build coverage comes from transformer-based clang-tidy checks.
