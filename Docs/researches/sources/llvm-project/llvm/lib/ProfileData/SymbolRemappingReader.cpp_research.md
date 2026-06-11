# Research: sources/llvm-project/llvm/lib/ProfileData/SymbolRemappingReader.cpp

Source group: `group-006377-66f4f940a0ff`
Grouped report: `Docs/researches/groups/group-006377-66f4f940a0ff_research.md`

## `sources/llvm-project/llvm/lib/ProfileData/SymbolRemappingReader.cpp`
Purpose: parses text symbol-remapping files used to canonicalize Itanium manglings during profile lookup. Important symbols are `SymbolRemappingReader::read`, `SymbolRemappingParseError`, and the `ItaniumManglingCanonicalizer::FragmentKind` / `EquivalenceError` mapping logic.

Dependencies: `line_iterator`, `MemoryBuffer`, `StringSwitch`, and the canonicalizer implementation behind `Canonicalizer.addEquivalence`. Integration role: preprocessing support for sample-profile readers/remappers so profile names can be matched after ABI/name changes. Risks/study notes: format is intentionally strict (`kind old new` with exactly three tokens), and ordering matters because reusing manglings in conflicting earlier remaps is rejected with a diagnostic.
