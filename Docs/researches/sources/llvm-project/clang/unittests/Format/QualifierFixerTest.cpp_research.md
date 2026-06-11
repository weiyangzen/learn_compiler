# Research: sources/llvm-project/clang/unittests/Format/QualifierFixerTest.cpp

Source group: `group-006122-818c02ff9371`
Grouped report: `Docs/researches/groups/group-006122-818c02ff9371_research.md`

## `sources/llvm-project/clang/unittests/Format/QualifierFixerTest.cpp`
- Purpose: exhaustive test suite for qualifier alignment/reordering (`const`, `volatile`, `static`, `inline`, etc.) in clang-format, including config parsing, token classification, templates, macros, comments, disabled regions, ranges, and language corner cases.
- Important symbols/config: `QualifierFixerTest : FormatTestBase`; `LeftRightQualifierAlignmentFixer::getTokenFromQualifier`; `Style.QualifierAlignment = QAS_{Left,Right,Custom}`; `Style.QualifierOrder`; helpers `prepareLeftRightOrderingForQualifierAlignmentFixer`, `isConfiguredQualifierOrType`, `isQualifierOrType`; shared `ReplacementCount`.
- Coverage highlights: invalid/duplicate/missing config rejection, left/right/custom ordering, function qualifiers vs type qualifiers, templates and dependent names (`typename`, `::template`), pointers-to-members, constrained templates, C++11 attributes, pointer nullability keywords, preprocessor boundaries, `clang-format off`, range-limited formatting, and “no-op” cases where replacements must remain zero.
- Dependencies: `QualifierAlignmentFixer.h`, `FormatTestBase.h`, `TestLexer.h`, clang token kinds (`tok::...`), lexer/annotator infrastructure.
- Integration role: this is a contract suite for one of the more syntax-sensitive formatter passes; it probes whether qualifier movement respects token roles, comments, macro-likeness, and non-type contexts.
- Risks: very high combinatorial surface; despite broad coverage, correctness depends on subtle token classification, so regressions can hide in contexts not represented here. Some behavior is explicitly conservative, e.g. avoiding macros, some struct/class forms, and non-configured tokens.
- Study notes: the tests reveal the pass is not just string shuffling; it relies on token identity, configured left/right partitions around `"type"`, and many exclusions to avoid semantic breakage.
