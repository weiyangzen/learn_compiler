# Research: sources/llvm-project/llvm/lib/Frontend/OpenMP/DirectiveNameParser.cpp

Source group: `group-006341-544791d4ed17`
Grouped report: `Docs/researches/groups/group-006341-544791d4ed17_research.md`

## `sources/llvm-project/llvm/lib/Frontend/OpenMP/DirectiveNameParser.cpp`

- Purpose: builds and queries a token-trie parser for OpenMP directive names across languages and spec versions.
- Important symbols:
  - `DirectiveNameParser::DirectiveNameParser(SourceLanguage)`: enumerates all directives, filters by language support, and inserts every versioned directive spelling.
  - `consume`: advances a parser state by token and rejects invalid transitions.
  - `tokenize`: whitespace-splits a directive spelling.
  - `insertName`, `insertTransition`, `State::next`: trie construction and traversal primitives.
- Dependencies:
  - Uses generated OpenMP metadata via `OMP.h`: `Directive_enumSize`, `getDirectiveLanguages`, `getOpenMPVersions`, `getOpenMPDirectiveName`.
  - Uses ADT helpers like `seq` and `SplitString`.
- Integration role:
  - Likely supports parsing multi-token directives incrementally, rather than matching only complete strings.
  - Encodes all known spellings for all OpenMP versions, so consumers can accept historical/current names through one structure.
- Risks:
  - Tokenization is pure whitespace splitting; if directive spelling rules require punctuation-sensitive handling, that must be solved before this layer.
  - All versions are inserted into one trie; collisions depend on `State::Value` overwrite behavior. If two directives share a full spelling across versions/languages, last insertion wins, though that may be intentional.
- Study notes:
  - This is a classic trie with `StringRef` token edges and an optional terminal `Directive` value.
  - The constructor’s version sweep is the key behavior; runtime parsing itself is straightforward.
