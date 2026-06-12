# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/SuspiciousMissingCommaCheck.cpp

## Purpose
Finds adjacent string literals in initializer lists that are likely missing a comma and have been implicitly concatenated.

## Important APIs/Data Structures
`SuspiciousMissingCommaCheck` stores `SizeThreshold` and `RatioThreshold`, matches initializer lists of string literals, and counts concatenated literal patterns. Includes visible here: `SuspiciousMissingCommaCheck.h`, `clang/AST/ASTContext.h`, `clang/ASTMatchers/ASTMatchFinder.h`. Defined functions/methods include `SuspiciousMissingCommaCheck::SuspiciousMissingCommaCheck`, `SuspiciousMissingCommaCheck::storeOptions`, `SuspiciousMissingCommaCheck::registerMatchers`, `SuspiciousMissingCommaCheck::check`. Option keys/constants referenced here include `, 5U)),
      RatioThreshold(std::stod(Options.get(`, `, 5U)) {}

void SuspiciousMissingCommaCheck::storeOptions(
    ClangTidyOptions::OptionMap &Opts) {
  Options.store(Opts, `. This file registers 1 matcher callback(s) with `Finder->addMatcher`. Custom AST matchers declared here include `StringLiteral, isConcatenatedLiteral, unsigned,
              MaxConcatenatedTokens`. Diagnostic fragments include: `suspicious string literal, probably missing a comma`.

## Control Flow
The matcher binds initializer lists; `check()` scans children for string literal concatenation and reports only when the list shape and ratio make accidental concatenation likely.

## Dependencies
Uses AST matchers, string literals, initializer lists, option storage, and clang-tidy diagnostics. Includes visible here: `SuspiciousMissingCommaCheck.h`, `clang/AST/ASTContext.h`, `clang/ASTMatchers/ASTMatchFinder.h`. Defined functions/methods include `SuspiciousMissingCommaCheck::SuspiciousMissingCommaCheck`, `SuspiciousMissingCommaCheck::storeOptions`, `SuspiciousMissingCommaCheck::registerMatchers`, `SuspiciousMissingCommaCheck::check`. Option keys/constants referenced here include `, 5U)),
      RatioThreshold(std::stod(Options.get(`, `, 5U)) {}

void SuspiciousMissingCommaCheck::storeOptions(
    ClangTidyOptions::OptionMap &Opts) {
  Options.store(Opts, `. This file registers 1 matcher callback(s) with `Finder->addMatcher`. Custom AST matchers declared here include `StringLiteral, isConcatenatedLiteral, unsigned,
              MaxConcatenatedTokens`. Diagnostic fragments include: `suspicious string literal, probably missing a comma`.

## Integration Points
Runs as a configurable clang-tidy check over aggregate initializers and reports source locations of suspicious concatenation.

## Risks
Intentional concatenation in tables can look suspicious; thresholds must balance noise and missed bugs; macros can alter perceived initializer structure.

## Test/Build Signals
Signals include option serialization for size/ratio thresholds and diagnostics only when concatenation is uncommon enough in the list.
