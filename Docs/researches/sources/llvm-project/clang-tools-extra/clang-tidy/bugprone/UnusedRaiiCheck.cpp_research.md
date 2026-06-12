# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/UnusedRaiiCheck.cpp

## Purpose
Implements warnings for unnamed RAII temporaries that are created and destroyed immediately.

## Important APIs/data structures
Defines `hasNonTrivialDestructor`, uses `mapAnyOf(cxxConstructExpr, cxxUnresolvedConstructExpr)`, and helper `reportDiagnostic` to add name-insertion fix-its.

## Control flow
The matcher binds construct expressions of record/template types with non-trivial destructors under compound statements. `check()` ignores macros and the last expression in a compound statement, diagnoses immediate destruction, and suggests adding `give_me_a_name`, handling default construction specially to avoid a most-vexing parse.

## Dependencies
Uses AST matchers, `ASTContext`, lexer/source ranges, construction expression APIs, and traversal settings from the header.

## Integration points
Implements `UnusedRaiiCheck.h`; registration is outside the listed subset.

## Risks
Fix-its are conservative but can still be awkward for complex source syntax; last-statement suppression intentionally avoids common expression-result false positives.

## Test/build signals
Tests should cover direct and unresolved construction, default arguments, init-list defaults, macros, last-statement suppression, non-trivial destructors, and fix-it ranges.
