# Research: sources/llvm-project/llvm/lib/Support/UnicodeNameToCodepoint.cpp

Source group: `group-006390-b11e4a9d7acc`
Grouped report: `Docs/researches/groups/group-006390-b11e4a9d7acc_research.md`

## `sources/llvm-project/llvm/lib/Support/UnicodeNameToCodepoint.cpp`
- Purpose: maps Unicode character names or aliases to code points, supports strict and loose matching, and computes nearest-name suggestions by edit distance.
- Important symbols: external generated blobs `UnicodeNameToCodepointDict`, `UnicodeNameToCodepointIndex`, and associated size constants back a compact trie-like dictionary; `Node` decodes one dictionary node and can reconstruct its `fullName()` by walking parents; `readNode()` parses the encoded node format; `startsWith()` implements strict or loose fragment matching while ignoring case/spacing/underscore/most medial hyphens.
- Name resolution paths: `nameToHangulCodePoint()` synthesizes Hangul syllables from jamo tables and Unicode composition constants; `nameToGeneratedCodePoint()` handles algorithmic names for CJK ideographs, Egyptian hieroglyphs, Tangut, Khitan, Nushu, Seal characters, and compatibility ideographs; `compareNode()` recursively walks the encoded trie for explicit names/aliases.
- Public API role: `nameToCodepointStrict()` enforces exact spelling/casing rules; `nameToCodepointLooseMatching()` returns both code point and canonicalized matched name; `nearestMatchesForCodepointName()` traverses the trie and applies Wagner-Fischer edit distance against normalized alnum-only uppercase names.
- Dependencies: LLVM string utilities (`toUpper`, `isAlnum`, `getAsUnsignedInteger`, `utohexstr`, `lower_bound`, `any_of`), `SmallString`, and Unicode declarations from `Unicode.h`.
- Risks: correctness depends on the external generated dictionary/index format staying in sync with `readNode()`. Loose matching has deliberate special cases, including the `O-E` exception around `U+1180`, so behavior is not a pure normalization pass. Edit-distance storage uses `char` cells, which is compact but assumes maximum relevant distances fit.
- Study notes: node names are stored reversed/fractured in the dictionary encoding and reassembled via reverse-copy during descent. The loose matcher normalizes away spaces, `_`, and most medial hyphens, but generated-name parsing still enforces uppercase hex in strict mode.
