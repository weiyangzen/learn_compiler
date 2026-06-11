# Research: sources/llvm-project/clang/unittests/Format/NumericLiteralInfoTest.cpp

Source group: `group-006122-818c02ff9371`
Grouped report: `Docs/researches/groups/group-006122-818c02ff9371_research.md`

## `sources/llvm-project/clang/unittests/Format/NumericLiteralInfoTest.cpp`
- Purpose: unit-tests the literal scanner/parsing helper `NumericLiteralInfo`, specifically its positional metadata for base marker, decimal point, exponent letter, and suffix start.
- Important symbols/config: `NumericLiteralInfo("...")`; `verifyInfo(...)`; `npos = llvm::StringRef::npos`; optional separator argument `('_')` to support underscore-separated literals.
- Coverage highlights: decimal/octal/binary/hex integers, decimal and hexadecimal floating literals, signed exponents, suffixes like `F128`, and mixed underscore cases.
- Dependencies: private header `../../lib/Format/NumericLiteralInfo.h` and `gtest`.
- Integration role: this is a low-level correctness gate for the formatter features tested more broadly in `NumericLiteralCaseTest.cpp`; if these positions are wrong, later case-rewrite logic will target wrong spans.
- Risks: only position fields are asserted; tests do not show validation of malformed literals, language mode differences, or full token classification beyond these offsets.
- Study notes: the expected offsets reveal the internal model: the parser records landmark indices instead of reconstructing semantic components, which is a compact API for downstream formatting passes.
