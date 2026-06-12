# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/SuspiciousStringviewDataUsageCheck.cpp

## Purpose
Warns when `string_view::data()` is passed to APIs likely expecting a NUL-terminated string, because string_view data need not be terminated.

## Important APIs/Data Structures
`SuspiciousStringviewDataUsageCheck` stores configured `StringViewTypes` and `AllowedCallees`, has traversal-kind and language-version overrides, and matches calls using `.data()` results. Includes visible here: `SuspiciousStringviewDataUsageCheck.h`, `../utils/Matchers.h`, `../utils/OptionsUtils.h`, `clang/AST/ASTContext.h`, `clang/ASTMatchers/ASTMatchFinder.h`. Defined functions/methods include `SuspiciousStringviewDataUsageCheck::SuspiciousStringviewDataUsageCheck`, `utils::options::parseStringList`, `SuspiciousStringviewDataUsageCheck::storeOptions`, `utils::options::serializeStringList`, `SuspiciousStringviewDataUsageCheck::isLanguageVersionSupported`, `SuspiciousStringviewDataUsageCheck::getCheckTraversalKind`, `SuspiciousStringviewDataUsageCheck::registerMatchers`, `matchers::isStatementIdenticalToBoundNode`, `matchers::matchesAnyListedRegexName`, `SuspiciousStringviewDataUsageCheck::check`. Option keys/constants referenced here include `, `. This file registers 1 matcher callback(s) with `Finder->addMatcher`. Diagnostic fragments include: `result of a `data()` call may not be null terminated, provide size `.

## Control Flow
Options configure recognized string-view types and safe callees; matchers bind `.data()` call expressions used as arguments; `check()` suppresses allowed callees and diagnoses unsafe uses.

## Dependencies
Uses AST matchers, option parsing/serialization, C++ language options, call/member-call expressions, and clang-tidy diagnostics. Includes visible here: `SuspiciousStringviewDataUsageCheck.h`, `../utils/Matchers.h`, `../utils/OptionsUtils.h`, `clang/AST/ASTContext.h`, `clang/ASTMatchers/ASTMatchFinder.h`. Defined functions/methods include `SuspiciousStringviewDataUsageCheck::SuspiciousStringviewDataUsageCheck`, `utils::options::parseStringList`, `SuspiciousStringviewDataUsageCheck::storeOptions`, `utils::options::serializeStringList`, `SuspiciousStringviewDataUsageCheck::isLanguageVersionSupported`, `SuspiciousStringviewDataUsageCheck::getCheckTraversalKind`, `SuspiciousStringviewDataUsageCheck::registerMatchers`, `matchers::isStatementIdenticalToBoundNode`, `matchers::matchesAnyListedRegexName`, `SuspiciousStringviewDataUsageCheck::check`. Option keys/constants referenced here include `, `. This file registers 1 matcher callback(s) with `Finder->addMatcher`. Diagnostic fragments include: `result of a `data()` call may not be null terminated, provide size `.

## Integration Points
Integrates with clang-tidy as a C++ string-view API check and supports project-specific type/callee configuration.

## Risks
APIs that accept pointer+length or tolerate non-terminated data must be allow-listed; aliases and wrappers need configuration; dataflow through temporaries is syntactically limited.

## Test/Build Signals
Signals include option defaults, allowed callee filtering, C++ gating, and diagnostics on `.data()` argument use.
