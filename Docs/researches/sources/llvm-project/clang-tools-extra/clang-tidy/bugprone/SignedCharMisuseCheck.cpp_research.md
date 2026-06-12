# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/SignedCharMisuseCheck.cpp

## Purpose
Detects likely misuse of `signed char` as character data or numeric values in conversions, comparisons, assignments, and container/string contexts.

## Important APIs/Data Structures
`SignedCharMisuseCheck` stores `DiagnoseSignedUnsignedCharComparisons` and `CharTypdefsToIgnore`; it uses helper predicates and matchers for signed-char expressions and typedef filtering. Includes visible here: `SignedCharMisuseCheck.h`, `../utils/OptionsUtils.h`, `clang/AST/ASTContext.h`, `clang/ASTMatchers/ASTMatchFinder.h`. Defined functions/methods include `SignedCharMisuseCheck::SignedCharMisuseCheck`, `SignedCharMisuseCheck::storeOptions`, `SignedCharMisuseCheck::charCastExpression`, `SignedCharMisuseCheck::registerMatchers`, `SignedCharMisuseCheck::check`. Option keys/constants referenced here include `, `, `, true)) {}

void SignedCharMisuseCheck::storeOptions(ClangTidyOptions::OptionMap &Opts) {
  Options.store(Opts, `. This file registers 5 matcher callback(s) with `Finder->addMatcher`. Diagnostic fragments include: `comparison between 'signed char' and 'unsigned char'`; `'signed char' to %0 conversion in array subscript; `; `'signed char' to %0 conversion; `.

## Control Flow
Options are read in the constructor, matchers bind suspicious conversions or comparisons, and `check()` emits diagnostics while respecting ignored typedef names and comparison option state.

## Dependencies
Depends on AST matchers, option parsing utilities, type inspection, and clang-tidy diagnostics. Includes visible here: `SignedCharMisuseCheck.h`, `../utils/OptionsUtils.h`, `clang/AST/ASTContext.h`, `clang/ASTMatchers/ASTMatchFinder.h`. Defined functions/methods include `SignedCharMisuseCheck::SignedCharMisuseCheck`, `SignedCharMisuseCheck::storeOptions`, `SignedCharMisuseCheck::charCastExpression`, `SignedCharMisuseCheck::registerMatchers`, `SignedCharMisuseCheck::check`. Option keys/constants referenced here include `, `, `, true)) {}

void SignedCharMisuseCheck::storeOptions(ClangTidyOptions::OptionMap &Opts) {
  Options.store(Opts, `. This file registers 5 matcher callback(s) with `Finder->addMatcher`. Diagnostic fragments include: `comparison between 'signed char' and 'unsigned char'`; `'signed char' to %0 conversion in array subscript; `; `'signed char' to %0 conversion; `.

## Integration Points
Exposes user-tunable behavior through clang-tidy options and integrates with matcher callbacks for expression-level findings.

## Risks
Intentional byte buffers often use character types; typedef filtering can under- or over-suppress findings; implicit casts may obscure whether the signedness is intentional.

## Test/Build Signals
Signals are option serialization, ignored typedef parsing, comparison-specific diagnostics, and cases where signed char flows into non-character APIs.
