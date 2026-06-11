# Research: sources/llvm-project/llvm/lib/Support/Unicode.cpp

Source group: `group-006390-b11e4a9d7acc`
Grouped report: `Docs/researches/groups/group-006390-b11e4a9d7acc_research.md`

## `sources/llvm-project/llvm/lib/Support/Unicode.cpp`
- Purpose: implements Unicode property queries and terminal column-width calculation using large generated/static range tables.
- Important symbols: `isPrintable(int UCS)` checks membership in Unicode 18.0-derived printable ranges plus a special case for `U+00AD`; `isFormatting(int UCS)` checks `Cf` category ranges; internal `charWidth(int UCS)` returns `-1`, `0`, `1`, or `2` based on printability, combining-mark membership, and East Asian/double-width ranges; `columnWidthUTF8(StringRef)` decodes UTF-8 and sums widths.
- Dependencies: `ConvertUTF.h` for strict UTF-8 to UTF-32 decoding and `UnicodeCharRanges.h` for `UnicodeCharRange`/`UnicodeCharSet`.
- Integration role: supports diagnostics, table formatting, and terminal-facing text rendering decisions throughout LLVM.
- Risks: width behavior is explicitly heuristic and terminal-dependent; emoji/CJK width choices may not match all environments. The fast ASCII path in `columnWidthUTF8()` rejects control bytes immediately, while malformed multibyte sequences return `ErrorInvalidUTF8`.
- Study notes: width 0 is only for non-spacing/enclosing combining marks, not all format characters. `columnWidthUTF8()` uses `getNumBytesForUTF8()` plus strict conversion per code point, so it validates incrementally rather than via a full-string decode.
