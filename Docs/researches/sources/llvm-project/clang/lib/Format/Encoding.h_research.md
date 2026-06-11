# Research: sources/llvm-project/clang/lib/Format/Encoding.h

Source group: `group-004908-8da2ce91e531`
Grouped report: `Docs/researches/groups/group-004908-8da2ce91e531_research.md`

## `sources/llvm-project/clang/lib/Format/Encoding.h`
- Purpose: provides small inline helpers for encoding-aware width calculation and escape-sequence parsing used by formatter measurement code.
- Important API: `Encoding` enum (`Encoding_UTF8`, `Encoding_Unknown`), `detectEncoding()`, `columnWidth()`, `columnWidthWithTabs()`, `getCodePointNumBytes()`, `isOctDigit()`, `isHexDigit()`, and `getEscapeSequenceLength()`.
- Dependencies: `clang/Basic/LLVM.h`, `llvm/Support/ConvertUTF.h`, and `llvm/Support/Unicode.h`. The implementation relies on LLVM UTF-8 legality checks and Unicode column-width computation.
- Integration role: this header underpins width-sensitive formatting in comments and strings, especially in `BreakableToken.cpp` and `ContinuationIndenter.cpp`, where split decisions must account for tabs, multibyte code points, and escape sequences.
- Risks: non-UTF-8 encodings are treated as generic 8-bit, so width is byte-count based. The `columnWidth()` comment explicitly notes a limitation for mixed printable/unprintable UTF-8 where additivity may break. Escape-sequence handling is C++-literal-oriented and assumes the input begins at `\`.
