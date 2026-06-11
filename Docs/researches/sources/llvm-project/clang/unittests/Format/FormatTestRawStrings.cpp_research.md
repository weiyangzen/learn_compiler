# Research: sources/llvm-project/clang/unittests/Format/FormatTestRawStrings.cpp

Source group: `group-006121-100ad9043a59`
Grouped report: `Docs/researches/groups/group-006121-100ad9043a59_research.md`

## `sources/llvm-project/clang/unittests/Format/FormatTestRawStrings.cpp`
- Purpose: exercises `clang::format::reformat` behavior for raw string literals, especially language-aware reformatting of embedded TextProto, C++, and JSON content.
- Important symbols: `FormatTestRawStrings::format()` wraps `reformat`, validates `FormattingAttemptStatus::FormatComplete`, records `ReplacementCount`, and applies replacements; helper style builders configure `RawStringFormats`, `ColumnLimit`, delimiters, enclosing functions, canonical delimiters, and base styles.
- Configuration under test: `FormatStyle::RawStringFormats` fields are the core surface here: `Language`, `Delimiters`, `EnclosingFunctions`, `CanonicalDelimiter`, and `BasedOnStyle`. Tests also cover `parseConfiguration`, `clang-format off/on`, and column-limit-driven breaking.
- Dependencies: public formatting API from `clang/Format/Format.h`, replacement helpers from `ReplacementTest.h`, `FormatTestUtils.h`, LLVM debug/memory support, and `gtest`.
- Integration role: this is a broad regression suite for the raw-string formatting pipeline, verifying interactions between outer C++ formatting and inner-language formatting, delimiter recognition, penalty estimation, argument breaking, and recognized enclosing function hooks.
- Risks and study notes: several tests encode subtle heuristics rather than pure syntax rules, including incomplete-format detection, multiline-argument follow-on breaking, canonical delimiter rewrite safety, and penalty calculations. One inline `TODO` documents a known non-optimizing formatter inconsistency when proto reformatting makes a previously single-line call overflow.
