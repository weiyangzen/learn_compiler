# Research: sources/llvm-project/clang/unittests/Format/SortIncludesTest.cpp

Source group: `group-006122-818c02ff9371`
Grouped report: `Docs/researches/groups/group-006122-818c02ff9371_research.md`

## `sources/llvm-project/clang/unittests/Format/SortIncludesTest.cpp`
- Purpose: large regression suite for C/C++/ObjC include sorting, deduplication, regrouping, main-header detection, cursor remapping, BOM/CRLF handling, raw-string immunity, and configuration switches.
- Important symbols/config: `SortIncludesTest : test::FormatTestBase`; `FmtStyle` and `tooling::IncludeStyle &Style`; `Style.IncludeBlocks = IBS_{Preserve,Merge,Regroup}`; `Style.IncludeCategories`; `Style.IncludeIsMainRegex`; `Style.IncludeIsMainSourceRegex`; `Style.MainIncludeChar`; `FmtStyle.SortIncludes.{Enabled,IgnoreCase,IgnoreExtension}`; `newCursor(...)`.
- Coverage highlights: plain sorting, trailing comments/whitespace, explicit sort priorities, main-header-first heuristics, comment-separated blocks, angle-vs-quote grouping, multiline includes, `clang-format off`, `#pragma hdrstop`, UTF-8 BOM, deduplication across and within blocks, affected range recalculation, CRLF cursor mapping, disabling for C#, raw-string literal protection, block-commented includes, and extension-agnostic sorting.
- Dependencies: `FormatTestBase.h`, `clang/Format/Format.h`, LLVM `StringRef`, `Debug`, `gtest`, tooling replacements/ranges.
- Integration role: primary behavioral spec for the core include-sorting subsystem shared across languages; also checks editor-facing cursor stability after replacements.
- Risks: many heuristics depend on filename, regex config, and line ending mode, so regressions can be platform- or project-style-specific. Several `#if 0` tests document known cursor/regrouping gaps.
- Study notes: this file is the best map of supported include-sorting features; the cursor tests are especially important because they expose non-formatting integration requirements for IDE users.
