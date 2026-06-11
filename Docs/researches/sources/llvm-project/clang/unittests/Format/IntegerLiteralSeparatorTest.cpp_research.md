# Research: sources/llvm-project/clang/unittests/Format/IntegerLiteralSeparatorTest.cpp

Source group: `group-006121-100ad9043a59`
Grouped report: `Docs/researches/groups/group-006121-100ad9043a59_research.md`

## `sources/llvm-project/clang/unittests/Format/IntegerLiteralSeparatorTest.cpp`
- Purpose: tests formatter support for inserting/removing digit separators in integer literals across multiple languages.
- Important symbols: fixture inherits `FormatTestBase`; tests mutate `FormatStyle::IntegerLiteralSeparator` fields such as `Binary`, `Decimal`, `Hex`, their `MinDigitsInsert` thresholds, and `DecimalMaxDigitsRemove`.
- Configuration under test: language-sensitive separator policy across C++, C#, Java, and JavaScript; also checks `Style.Standard = FormatStyle::LS_Cpp11` to confirm unsupported standards avoid quote insertion.
- Dependencies: `FormatTestBase.h` and formatter style/literal parsing support through `Format.h`.
- Integration role: validates a narrowly scoped transformation pass that must understand numeral bases, suffixes, signs, skip ranges disabled by `clang-format off`, and avoid touching floating-point literals.
- Risks and study notes: tests show separator logic is lexical but nontrivial: it must preserve suffix semantics (`n`, `ull`, units like `ms`), respect partial formatting ranges, and distinguish integer from floating-point tokens. The file is effectively the spec for cross-language separator normalization.
