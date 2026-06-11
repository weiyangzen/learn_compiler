# Research: sources/llvm-project/llvm/include/llvm/ProfileData/SymbolRemappingReader.h

Source group: `group-006229-45868fe3e6c1`
Grouped report: `Docs/researches/groups/group-006229-45868fe3e6c1_research.md`

## `sources/llvm-project/llvm/include/llvm/ProfileData/SymbolRemappingReader.h`
Defines parsing and lookup for Itanium C++ symbol remapping files used to treat mangled fragments as equivalent across builds. Core symbols are `SymbolRemappingParseError`, `SymbolRemappingReader::read/insert/lookup`, and the `Key` abstraction backed by `ItaniumManglingCanonicalizer`. Dependencies are narrow but important: `MemoryBuffer`, `Error`, `StringRef`, and the canonicalizer implementation. Integration role is support infrastructure for `SampleProfileReaderItaniumRemapper`; risk is that unsupported or invalid manglings collapse to `Key()` and therefore silently become non-remappable unless callers check.
