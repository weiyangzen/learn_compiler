# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/SwappedArgumentsCheck.cpp

## Purpose
Finds calls where two adjacent arguments appear swapped because each undergoes an implicit conversion to the other parameter type.

## Important APIs/Data Structures
`SwappedArgumentsCheck` uses helpers `ignoreNoOpCasts`, `isImplicitCastCandidate`, `areTypesSemiEqual`, and `areArgumentsPotentiallySwapped`, plus fix-it replacement creation. Includes visible here: `SwappedArgumentsCheck.h`, `clang/AST/ASTContext.h`, `clang/Lex/Lexer.h`, `clang/Tooling/FixIt.h`, `llvm/ADT/SmallPtrSet.h`. Defined functions/methods include `SwappedArgumentsCheck::registerMatchers`, `SwappedArgumentsCheck::check`, `tooling::fixit::createReplacement`. This file registers 1 matcher callback(s) with `Finder->addMatcher`. Diagnostic fragments include: `argument with implicit conversion from %0 `.

## Control Flow
The matcher binds non-template-instantiation calls; `check()` walks arguments, detects paired implicit casts, compares from/to types, avoids reusing arguments, and suggests swapping source text.

## Dependencies
Uses AST matchers, cast expressions, `QualType`, `SmallPtrSet`, `tooling::fixit::createReplacement`, and clang-tidy diagnostics. Includes visible here: `SwappedArgumentsCheck.h`, `clang/AST/ASTContext.h`, `clang/Lex/Lexer.h`, `clang/Tooling/FixIt.h`, `llvm/ADT/SmallPtrSet.h`. Defined functions/methods include `SwappedArgumentsCheck::registerMatchers`, `SwappedArgumentsCheck::check`, `tooling::fixit::createReplacement`. This file registers 1 matcher callback(s) with `Finder->addMatcher`. Diagnostic fragments include: `argument with implicit conversion from %0 `.

## Integration Points
Runs as a call-site clang-tidy check and can provide source rewrites when replacement ranges are valid.

## Risks
Type similarity is intentionally approximate and can miss semantic swaps of same-type arguments; implicit conversions may be benign overload behavior; source replacement can fail in macro contexts.

## Test/Build Signals
Signals include non-template matcher gating, implicit cast classification, used-argument tracking, and fix-it generation for swapped expressions.
