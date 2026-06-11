# Research: sources/llvm-project/clang/unittests/Format/CleanupTest.cpp

Source group: `group-006117-7d7f24fa8df5`
Grouped report: `Docs/researches/groups/group-006117-7d7f24fa8df5_research.md`

## `sources/llvm-project/clang/unittests/Format/CleanupTest.cpp`
Purpose: tests cleanup-oriented formatter utilities beyond raw whitespace formatting: namespace removal, redundant comma/colon cleanup, include insertion/deletion sorting, and replacement-aware cleanup. Unlike the other files, it includes formatter APIs directly and defines local helper fixtures.

Important symbols/configuration: `CleanupTest` wraps `format::cleanup`, `applyAllReplacements`, and offset-to-range helpers. `CleanUpReplacementsTest` extends `tooling::ReplacementTest` and adds helpers for synthetic `tooling::Replacement` creation (`createReplacement`, `createInsertion`, `createDeletion`), `cleanupAroundReplacements`, `formatReplacements`, and source offset calculation via `RewriterTestContext`. The tests exercise `getLLVMStyle()` and `getGoogleStyle(...)`, plus `BraceWrapping.AfterNamespace` for namespace cleanup cases.

Dependencies/integration role: directly depends on `clang/Format/Format.h`, `clang/Tooling/Core/Replacement.h`, the local `../Tooling/ReplacementTest.h`, and `gtest/gtest.h`. It sits closer to the formatting/cleanup API boundary than the `FormatTestBase`-driven files, validating post-edit cleanup and replacement pipelines used by tooling and refactoring flows.

Risks: cleanup is range-sensitive. Multiple tests confirm that edits should only affect touched regions and that syntax errors or unaffected ranges must limit cleanup scope. Known `FIXME` expectations document unresolved behavior around trailing commas in braces. Include insertion/deletion also has ordering and grouping risk because style-specific header blocks must remain stable after synthetic replacements.

Study notes: this file is best read in two halves. The first fixture (`CleanupTest`) covers AST/token cleanup behaviors on raw code strings; the second (`CleanUpReplacementsTest`) covers tooling integration after explicit replacements. The replacement tests are especially relevant if studying how clang-format composes with automated code modifications rather than standalone formatting.
