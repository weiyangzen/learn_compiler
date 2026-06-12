# Research: sources/llvm-project/clang-tools-extra/unittests/clang-tidy/IncludeCleanerTest.cpp

## Purpose
This file tests `misc::IncludeCleanerCheck` for removing unused includes and adding missing direct includes. It covers regular headers, system headers, IWYU pragmas, macro expansions, deduplication, and ignore-list configuration.

## Important APIs/data structures
- `appendPathFileSystemIndependent` builds native-style paths with `llvm::sys::path::append` so ignore-header regexes work across host platforms.
- Uses `ClangTidyOptions::CheckOptions` keys such as `test-check-0.IgnoreHeaders` and `test-check-0.DeduplicateFindings`.
- Uses `llvm::Annotations` to pin expected diagnostic offsets for duplicated missing-include reports.
- Additional virtual file contents model `#pragma once`, transitive includes, public/private IWYU pragmas, and declarations.

## Control flow
- Each test builds pre-change code, expected post-change code, optional options, and a virtual file map, then runs `runCheckOnCode<IncludeCleanerCheck>`.
- Unused-include tests expect include lines to be deleted unless ignored or protected by pragmas.
- Missing-include tests expect direct include insertions for declarations reachable only transitively, with one diagnostic by default and two when deduplication is disabled.
- Later tests check diagnostics-only cases for macro-expanded declarations and regex-based warning matching for unused and missing include messages.

## Dependencies
- Depends on `misc/IncludeCleanerCheck.h`, clang-tidy diagnostic/options harnesses, LLVM path/regex/annotations utilities, GoogleMock matchers, and GoogleTest.
- Uses the virtual-file support built into `runCheckOnCode` rather than touching real headers.

## Integration points
- Confirms clang-tidy option parsing for include-cleaner-specific settings.
- Validates integration with include-cleaner/IWYU analysis by modeling private header remapping and system-header spelling.
- Provides unit-level coverage complementary to lit tests that check command-line behavior.

## Risks
- Expected text is newline-sensitive and can fail after unrelated formatting or include-sorting changes.
- Ignore-header matching combines literal spellings, angle includes, and regex-escaped native paths; Windows and POSIX path differences are a recurring risk.
- Deduplication depends on stable diagnostic ordering and first-use source offsets.

## Test/build signals
- Build signal: the file compiles into clang-tidy unit tests with LLVM regex/path and annotations support.
- Runtime signal: exact transformed source equality and diagnostic count/message/offset assertions pass.
