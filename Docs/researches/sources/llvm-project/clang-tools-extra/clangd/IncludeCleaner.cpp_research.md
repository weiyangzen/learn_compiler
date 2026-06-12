# Research: sources/llvm-project/clang-tools-extra/clangd/IncludeCleaner.cpp

## Purpose
This file implements clangd's include-cleaner diagnostics for unused includes and missing direct includes. It adapts clangd include/preprocessor state to the clang-include-cleaner library, filters results according to clangd policy/config, and produces diagnostics with individual and batch fixes.

## Important APIs/data structures
- `computeIncludeCleanerFindings()` returns `IncludeCleanerFindings` containing unused `Inclusion`s and missing include diagnostic info.
- `issueIncludeCleanerDiagnostics()` converts findings into clangd `Diag` objects and attaches fixes.
- `convertIncludes()` transforms clangd `IncludeStructure` entries into `include_cleaner::Includes`.
- `collectMacroReferences()` records macro references from clangd macro tracking for include-cleaner analysis.
- `isPreferredProvider()` checks whether a specific include is the best provider for a symbol among ranked providers.
- Internal helpers generate missing/unused diagnostics, aggregate remove-all/add-all/fix-all edits, and decide whether an include may be considered unused.

## Control flow
`computeIncludeCleanerFindings()` skips Objective-C, converts includes, collects macro references, and calls `include_cleaner::walkUsed()` over local top-level declarations. For each explicit reference, it marks matched direct includes as used, treats main-file/preamble-patch/resource-dir providers as satisfied, and records missing include info when no direct provider satisfies the reference. Missing diagnostics are sorted and uniqued. Unused includes are direct main-file includes not marked used and passing policy checks such as non-builtin, not IWYU keep, allowed angled policy, private/public pragmas, and multiple-include guards.

`issueIncludeCleanerDiagnostics()` creates missing-include notes with insertion fixes and unused-include warnings with removal fixes. It also adds batch fixes for removing all unused includes, adding all missing includes, and fixing both when applicable.

## Dependencies
The implementation depends on clang-include-cleaner analysis/record/types/spelling APIs, clangd `ParsedAST`, `Headers`, diagnostics, preamble patch, source utilities, format style lookup, `ThreadsafeFS`, clang preprocessor/header search, standard library header recognition, and LLVM containers/regex/path utilities.

## Integration points
Findings are consumed by clangd diagnostic publication. Hover reuses `convertIncludes()`, `collectMacroReferences()`, and `isPreferredProvider()` to explain include providers and used symbols. Missing include fixes use clang tooling `HeaderIncludes`, while ignore/angled/quoted filters come from clangd configuration.

## Risks
The analysis intentionally avoids ObjC and is conservative around umbrella/system headers, private/public mappings, and headers without include guards. Missing-reference locations can originate in macros or stale preambles; the code maps to main-file include locations cautiously. Diagnostic fix generation can skip insertions if `HeaderIncludes` detects an existing spelling or disabled-region edge case. Batch missing-include fixes deduplicate by edit text, which can merge logically distinct symbols from the same header.

## Test/build signals
Tests should cover unused include eligibility, IWYU keep/export/private pragmas, stdlib angled behavior, ignored header filters, missing include insertion spelling and angled/quoted overrides, macro references, duplicate missing diagnostics, batch fixes, and no diagnostics for ObjC. Build signals are sensitive to clang-include-cleaner API changes, format style lookup, and `IncludeStructure` fields.
