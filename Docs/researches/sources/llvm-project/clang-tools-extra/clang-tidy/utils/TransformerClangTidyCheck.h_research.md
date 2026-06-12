# Research: sources/llvm-project/clang-tools-extra/clang-tidy/utils/TransformerClangTidyCheck.h

## Purpose
`TransformerClangTidyCheck.h` declares a base clang-tidy check for implementing checks as Clang Transformer rewrite rules.

## Important APIs/data structures
- `TransformerClangTidyCheck` derives from `ClangTidyCheck`.
- Constructors accept no rule, a rule factory, or a ready `RewriteRuleWith<std::string>`.
- `setRule()` installs the rule and requires explanations for all cases.
- `registerPPCallbacks()`, `registerMatchers()`, `check()`, and `storeOptions()` integrate transformer rules with clang-tidy.
- Private `IncludeInserter` handles `AddInclude` transformer edits.

## Control flow
Derived checks construct or set the rewrite rule during initialization, then the base class handles matcher registration and diagnostic emission.

## Dependencies
It depends on clang-tidy, `IncludeInserter`, `IncludeSorter`, AST matchers, and Clang Transformer APIs.

## Integration points
This base is a bridge for checks that are naturally expressed as rewrite rules and want clang-tidy option handling, diagnostics, and include insertion.

## Risks
The rule must be set before matcher registration. Checks overriding `storeOptions()` should call the base implementation to preserve `IncludeStyle`.

## Test/build signals
Compilation validates transformer API compatibility. Behavioral tests should instantiate small rewrite-rule checks and inspect emitted diagnostics and include edits.
