# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/SwitchMissingDefaultCaseCheck.cpp

## Purpose
Warns when a `switch` statement has no `default` label, encouraging explicit handling of otherwise unmatched values.

## Important APIs/Data Structures
`SwitchMissingDefaultCaseCheck` is a `ClangTidyCheck` with a matcher for switch statements lacking default cases and optional handling for enum coverage. Includes visible here: `SwitchMissingDefaultCaseCheck.h`. Defined functions/methods include `SwitchMissingDefaultCaseCheck::registerMatchers`, `SwitchMissingDefaultCaseCheck::check`. This file registers 1 matcher callback(s) with `Finder->addMatcher`. Custom AST matchers declared here include `SwitchStmt, hasDefaultCase`. Diagnostic fragments include: `switching on non-enum value without `.

## Control Flow
Matcher registration identifies target `switch` statements; `check()` emits a diagnostic at the switch location when no default label is present.

## Dependencies
Uses AST matchers, switch statement AST nodes, language-independent clang-tidy diagnostics. Includes visible here: `SwitchMissingDefaultCaseCheck.h`. Defined functions/methods include `SwitchMissingDefaultCaseCheck::registerMatchers`, `SwitchMissingDefaultCaseCheck::check`. This file registers 1 matcher callback(s) with `Finder->addMatcher`. Custom AST matchers declared here include `SwitchStmt, hasDefaultCase`. Diagnostic fragments include: `switching on non-enum value without `.

## Integration Points
Runs during clang-tidy AST traversal as a simple control-flow completeness check.

## Risks
Some enum switches intentionally omit default to get compiler exhaustiveness warnings; generated code and macros may make adding defaults undesirable.

## Test/Build Signals
Signals include switch matcher behavior, default-label absence, and diagnostics for switches over integer and enum conditions.
