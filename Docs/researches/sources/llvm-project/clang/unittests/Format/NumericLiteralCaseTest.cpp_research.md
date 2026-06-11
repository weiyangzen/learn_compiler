# Research: sources/llvm-project/clang/unittests/Format/NumericLiteralCaseTest.cpp

Source group: `group-006122-818c02ff9371`
Grouped report: `Docs/researches/groups/group-006122-818c02ff9371_research.md`

## `sources/llvm-project/clang/unittests/Format/NumericLiteralCaseTest.cpp`
- Purpose: regression/behavior test suite for clang-format’s numeric literal case normalization across prefixes, hex digits, exponent markers, suffixes, range formatting, disabled regions, and underscore-separated literals in non-C++ languages.
- Important symbols/config: `NumericLiteralCaseTest : FormatTestBase`; `Style.NumericLiteralCase.{Prefix, HexDigit, ExponentLetter, Suffix}` with `FormatStyle::NLCS_{Leave,Upper,Lower}`; `Style.Language` switched to `LK_CSharp`, `LK_Java`, `LK_JavaScript`.
- Coverage highlights: binary/octal/hex prefixes, floating-point suffix cartesian product over all listed C++23 suffixes, user-defined literals left untouched, `// clang-format off/on` exclusion, and JavaScript-specific `0o`/`0O` handling.
- Dependencies: `FormatTestBase.h`, LLVM `StringRef`, `std::array`, and formatter helpers `getLLVMStyle()` / `verifyFormat(...)`.
- Integration role: validates formatter token classification and rewrite rules rather than parser semantics; especially useful for guarding multi-language numeric formatting behavior.
- Risks: tests are heavily example-driven, so unsupported literal forms or language-specific edge cases may still be untested; comments indicate intentional exemptions for user-defined literals and disabled regions that could mask overly broad rewrites.
- Study notes: the file effectively documents the intended transformation matrix for `NumericLiteralCase`; reading by test name gives the formatter contract more clearly than implementation likely would.
