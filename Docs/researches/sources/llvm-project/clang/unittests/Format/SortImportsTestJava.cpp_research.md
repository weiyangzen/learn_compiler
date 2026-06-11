# Research: sources/llvm-project/clang/unittests/Format/SortImportsTestJava.cpp

Source group: `group-006122-818c02ff9371`
Grouped report: `Docs/researches/groups/group-006122-818c02ff9371_research.md`

## `sources/llvm-project/clang/unittests/Format/SortImportsTestJava.cpp`
- Purpose: verifies Java import sorting/grouping rules, including static-import placement, configured group prefixes, range-limited sorting, and formatter-off handling.
- Important symbols/config: `SortImportsTestJava : testing::Test`; `FmtStyle = getGoogleStyle(LK_Java)`; `FmtStyle.JavaImportGroups = {"com.test", "org", "com"}`; `FmtStyle.SortIncludes.IgnoreCase = true`; `FmtStyle.SortJavaStaticImport = SJSIO_{Before,After}`.
- Coverage highlights: static-vs-normal splitting, case ordering, insertion into existing split groups, fallback placement of unspecified groups, no sorting outside range, comment attachment around affected imports, deduplication, package-statement handling, class-declaration stop condition, and non-import false positives like `importFile()`.
- Dependencies: `clang/Format/Format.h`, `gtest`, tooling ranges and replacement utilities through the format API.
- Integration role: language-specific front-end test for the shared import-sorting engine, ensuring Java semantics differ correctly from JS/C++.
- Risks: behavior is strongly style-driven; grouping depends on configured prefix order, and tests show sorting stops at structural boundaries like class declarations, so embedded strings/comments with `import` text are intentionally ignored.
- Study notes: unlike JS, Java import sorting is mostly line-level and group-level; the constructor setup is the key entry point for understanding expected behavior.
