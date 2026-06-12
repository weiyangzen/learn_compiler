# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/SuspiciousEnumUsageCheck.cpp

## Purpose
Finds suspicious enum operations, especially mixing values from different enum types and non-power-of-two enum constants used as bitmask values in strict mode.

## Important APIs/Data Structures
`SuspiciousEnumUsageCheck` stores `StrictMode`; helper structures/functions compute enum value ranges, enum length, non-power-of-two literal counts, and bitmask-likeness. Includes visible here: `SuspiciousEnumUsageCheck.h`, `clang/AST/ASTContext.h`, `clang/ASTMatchers/ASTMatchFinder.h`, `algorithm`. Defined functions/methods include `llvm::APSInt::compareValues`, `std::distance`, `llvm::count_if`, `SuspiciousEnumUsageCheck::SuspiciousEnumUsageCheck`, `SuspiciousEnumUsageCheck::storeOptions`, `SuspiciousEnumUsageCheck::registerMatchers`, `SuspiciousEnumUsageCheck::checkSuspiciousBitmaskUsage`, `SuspiciousEnumUsageCheck::check`. Option keys/constants referenced here include `, false)) {}

void SuspiciousEnumUsageCheck::storeOptions(ClangTidyOptions::OptionMap &Opts) {
  Options.store(Opts, `. This file registers 4 matcher callback(s) with `Finder->addMatcher`.

## Control Flow
Matchers bind different-enum binary `|`, same-enum `+`/`|`, enum-integer operations, and compound assignments; `check()` first handles different enum ranges, then strict-mode bitmask diagnostics with notes.

## Dependencies
Uses AST matchers, `EnumDecl`, `EnumConstantDecl`, `llvm::APSInt`, algorithms over enumerators, and clang-tidy diagnostics. Includes visible here: `SuspiciousEnumUsageCheck.h`, `clang/AST/ASTContext.h`, `clang/ASTMatchers/ASTMatchFinder.h`, `algorithm`. Defined functions/methods include `llvm::APSInt::compareValues`, `std::distance`, `llvm::count_if`, `SuspiciousEnumUsageCheck::SuspiciousEnumUsageCheck`, `SuspiciousEnumUsageCheck::storeOptions`, `SuspiciousEnumUsageCheck::registerMatchers`, `SuspiciousEnumUsageCheck::checkSuspiciousBitmaskUsage`, `SuspiciousEnumUsageCheck::check`. Option keys/constants referenced here include `, false)) {}

void SuspiciousEnumUsageCheck::storeOptions(ClangTidyOptions::OptionMap &Opts) {
  Options.store(Opts, `. This file registers 4 matcher callback(s) with `Finder->addMatcher`.

## Integration Points
Configurable through `StrictMode`; integrates as an expression-level clang-tidy check for enum operators.

## Risks
Bitmask detection is heuristic and range-based; enums with deliberate aggregate constants or overlapping ranges can be noisy; empty enums require special handling.

## Test/Build Signals
Signals include strict-mode option storage, disjoint-range suppression, non-power-of-two diagnostics, and note emission at bitmask use sites.
