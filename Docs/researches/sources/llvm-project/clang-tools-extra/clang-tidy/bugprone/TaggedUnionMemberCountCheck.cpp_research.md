# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/TaggedUnionMemberCountCheck.cpp

## Purpose
Compares the number of variants in a union-like record with the number of tag enum values to catch mismatched tagged-union definitions.

## Important APIs/Data Structures
`TaggedUnionMemberCountCheck` stores `StrictMode`, counting-enum heuristic enablement, prefix/suffix option lists, and helpers for enum-name recognition and value counting. Includes visible here: `TaggedUnionMemberCountCheck.h`, `../utils/OptionsUtils.h`, `clang/ASTMatchers/ASTMatchFinder.h`, `llvm/ADT/STLExtras.h`, `llvm/ADT/SmallSet.h`. Defined functions/methods include `TaggedUnionMemberCountCheck::TaggedUnionMemberCountCheck`, `TaggedUnionMemberCountCheck::storeOptions`, `utils::options::serializeStringList`, `TaggedUnionMemberCountCheck::registerMatchers`, `TaggedUnionMemberCountCheck::isCountingEnumLikeName`, `TaggedUnionMemberCountCheck::getNumberOfEnumValues`, `llvm::APSInt::isSameValue`, `llvm::APSInt::get`, `TaggedUnionMemberCountCheck::check`. Option keys/constants referenced here include `StrictModeOptionName`, `EnableCountingEnumHeuristicOptionName`, `CountingEnumPrefixesOptionName`, `CountingEnumSuffixesOptionName`. This file registers 1 matcher callback(s) with `Finder->addMatcher`. Custom AST matchers declared here include `RecordDecl, fieldCountOfKindIsOne,
               ast_matchers::internal::Matcher<FieldDecl>, InnerMatcher,
               StringRef, BindName`. Diagnostic fragments include: `tagged union has more data members (%0) than tags (%1)!`; `tagged union has fewer data members (%0) than tags (%1)!`; `assuming that this constant is just an auxiliary value and not `.

## Control Flow
Options are read and parsed, matchers bind records/unions and nearby enum tags, helper methods count meaningful enum values, and `check()` diagnoses count mismatches depending on strict mode.

## Dependencies
Uses AST matchers, record and enum declarations, clang-tidy option parsing, string prefix/suffix checks, and diagnostics. Includes visible here: `TaggedUnionMemberCountCheck.h`, `../utils/OptionsUtils.h`, `clang/ASTMatchers/ASTMatchFinder.h`, `llvm/ADT/STLExtras.h`, `llvm/ADT/SmallSet.h`. Defined functions/methods include `TaggedUnionMemberCountCheck::TaggedUnionMemberCountCheck`, `TaggedUnionMemberCountCheck::storeOptions`, `utils::options::serializeStringList`, `TaggedUnionMemberCountCheck::registerMatchers`, `TaggedUnionMemberCountCheck::isCountingEnumLikeName`, `TaggedUnionMemberCountCheck::getNumberOfEnumValues`, `llvm::APSInt::isSameValue`, `llvm::APSInt::get`, `TaggedUnionMemberCountCheck::check`. Option keys/constants referenced here include `StrictModeOptionName`, `EnableCountingEnumHeuristicOptionName`, `CountingEnumPrefixesOptionName`, `CountingEnumSuffixesOptionName`. This file registers 1 matcher callback(s) with `Finder->addMatcher`. Custom AST matchers declared here include `RecordDecl, fieldCountOfKindIsOne,
               ast_matchers::internal::Matcher<FieldDecl>, InnerMatcher,
               StringRef, BindName`. Diagnostic fragments include: `tagged union has more data members (%0) than tags (%1)!`; `tagged union has fewer data members (%0) than tags (%1)!`; `assuming that this constant is just an auxiliary value and not `.

## Integration Points
Runs as a configurable clang-tidy check for C-style tagged unions and project-specific counting-enum naming conventions.

## Risks
Heuristics for associating tags and unions are naming/structure based; count sentinel enumerators require prefix/suffix configuration; strict mode can increase noise.

## Test/Build Signals
Signals include option defaults, parsed prefix/suffix overrides, count comparisons, and separate diagnostics for too many/few union members.
