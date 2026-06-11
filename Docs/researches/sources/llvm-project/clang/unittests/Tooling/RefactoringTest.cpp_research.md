# Research: sources/llvm-project/clang/unittests/Tooling/RefactoringTest.cpp

Source group: `group-006130-ce1a87466666`
Grouped report: `Docs/researches/groups/group-006130-ce1a87466666_research.md`

## `sources/llvm-project/clang/unittests/Tooling/RefactoringTest.cpp`
- Purpose: broad regression suite for `clang::tooling` refactoring primitives: `Replacement`, `Replacements`, `Range`, `AtomicChange`, file grouping, formatting/application helpers, and merged-edit behavior.
- Important symbols/configuration: `checkReplacementError()` validates structured `ReplacementError` payloads; `TestVisitor` plus small AST visitors exercise `Replacement` construction from AST nodes and spelling locations; `FlushRewrittenFilesTest`, `AtomicChangeTest`, `ApplyAtomicChangesTest`, and `MergeReplacementsTest` cover disk flush, YAML round-trip, formatting/cleanup policy, include insertion/removal, and merge semantics. `ApplyChangesSpec` toggles `Cleanup`, `Format`, and style (`format::getLLVMStyle()` or explicit YAML style text).
- Dependencies: `clang/Tooling/Refactoring.h`, `clang/Tooling/Refactoring/AtomicChange.h`, `clang/Format/Format.h`, `clang/Rewrite/Core/Rewriter.h`, `clang/Tooling/Tooling.h`, AST/Frontend classes, LLVM VFS/filesystem, and `ReplacementTest`/`RewriterTestContext` fixtures.
- Integration role: this file defines the behavior contract for tooling edits: overlap detection, duplicate insertion handling, path normalization/grouping, cursor shift computation, cross-file formatting, and cleanup of syntactic artifacts after removal. Downstream refactoring utilities rely on these semantics staying stable.
- Risks: tests are dense and behavior-driven, so subtle ordering rules are easy to break without obvious API changes; some assertions are whitespace-sensitive YAML/string goldens; there is duplicated temp-file logic here and in `RewriterTestContext.h`; AST-node replacement tests assume exact source offsets/spelling behavior around macros.
- Study notes: read in clusters rather than linearly: `Replacement` application/addition rules, `Range` transformation math, `AtomicChange` serialization/edit aggregation, then `applyAtomicChanges()` formatting/cleanup cases. The merge tests are especially useful for understanding how sequential edits are collapsed into a single replacement set.
