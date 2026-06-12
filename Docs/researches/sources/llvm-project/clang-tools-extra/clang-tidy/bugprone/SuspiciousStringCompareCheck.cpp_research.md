# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/SuspiciousStringCompareCheck.cpp

## Purpose
Detects suspicious use of string comparison functions where the integer result is treated as boolean, compared to nonzero constants, or negated in misleading ways.

## Important APIs/Data Structures
`SuspiciousStringCompareCheck` stores `WarnOnImplicitComparison` and `WarnOnLogicalNotComparison`; matchers identify configured string compare calls and surrounding comparison operators. Includes visible here: `SuspiciousStringCompareCheck.h`, `../utils/OptionsUtils.h`, `clang/AST/ASTContext.h`, `clang/ASTMatchers/ASTMatchFinder.h`, `clang/Lex/Lexer.h`. Defined functions/methods include `SuspiciousStringCompareCheck::SuspiciousStringCompareCheck`, `SuspiciousStringCompareCheck::storeOptions`, `SuspiciousStringCompareCheck::registerMatchers`, `SuspiciousStringCompareCheck::check`, `FixItHint::CreateInsertion`, `FixItHint::CreateRemoval`, `CharSourceRange::getTokenRange`. Option keys/constants referenced here include `, true)),
      WarnOnLogicalNotComparison(
          Options.get(`, `, `. This file registers 5 matcher callback(s) with `Finder->addMatcher`. Diagnostic fragments include: `function %0 is called without explicitly comparing result`; `function %0 is compared using logical not operator`; `function %0 is compared to a suspicious constant`; `results of function %0 used by operator '%1'`.

## Control Flow
`registerMatchers()` binds strcmp-like calls in implicit boolean contexts, logical-not contexts, and comparisons; `check()` diagnoses based on which surrounding expression matched and option state.

## Dependencies
Uses AST matchers, option storage, call expressions, binary/unary operators, and clang-tidy diagnostics. Includes visible here: `SuspiciousStringCompareCheck.h`, `../utils/OptionsUtils.h`, `clang/AST/ASTContext.h`, `clang/ASTMatchers/ASTMatchFinder.h`, `clang/Lex/Lexer.h`. Defined functions/methods include `SuspiciousStringCompareCheck::SuspiciousStringCompareCheck`, `SuspiciousStringCompareCheck::storeOptions`, `SuspiciousStringCompareCheck::registerMatchers`, `SuspiciousStringCompareCheck::check`, `FixItHint::CreateInsertion`, `FixItHint::CreateRemoval`, `CharSourceRange::getTokenRange`. Option keys/constants referenced here include `, true)),
      WarnOnLogicalNotComparison(
          Options.get(`, `, `. This file registers 5 matcher callback(s) with `Finder->addMatcher`. Diagnostic fragments include: `function %0 is called without explicitly comparing result`; `function %0 is compared using logical not operator`; `function %0 is compared to a suspicious constant`; `results of function %0 used by operator '%1'`.

## Integration Points
Runs over C and C++ call sites for standard string comparison APIs and configurable warning categories.

## Risks
Some projects intentionally use strcmp truthiness; comparison to specific values can be correct but nonportable if assuming exact magnitude; options must tune legacy code noise.

## Test/Build Signals
Signals include option serialization, implicit-comparison matcher coverage, logical-not matcher coverage, and diagnostic branching by bound node.
