# Research: sources/llvm-project/llvm/include/llvm/Object/ELF.h

Source group: `group-006224-f8d5e382f2b5`
Grouped report: `Docs/researches/groups/group-006224-f8d5e382f2b5_research.md`

## `sources/llvm-project/llvm/include/llvm/Object/ELF.h`
- Purpose: central format parser for ELF binaries. `ELFFile<ELFT>` exposes validated access to headers, sections, segments, symbols, relocations, notes, versioning, string tables, synthetic/fake sections, and special relocation encodings.
- Important symbols: `ELFFile<ELFT>` template parameterizes endianness/word size; helpers like `getPhNum/getShNum/getShStrNdx` implement extended-index decoding via section 0; `decodeCrel` handles compressed relocation streams; `getVersionDefinitions`, `getVersionDependencies`, `loadVersionMap`, `getDynSymtabSize`, `notes_begin`, `createFakeSections`, and `sections()` are major parsing/validation entry points.
- Dependencies: `ELFTypes.h` provides all packed ABI layouts; `BinaryFormat/ELF.h` provides constants; `DataExtractor` handles ULEB/SLEB decoding; `Object/Error.h` provides parse errors.
- Integration role: this is the low-level parser used by higher-level ELF object wrappers and by format-aware tooling that needs safe section/symbol/segment traversal.
- Risks: many APIs return raw pointers or `ArrayRef` views into the backing buffer after validation, so consumers must preserve buffer lifetime; fake sections are a best-effort recovery path for stripped binaries and can change downstream assumptions; multiple fallback code paths infer state when section headers are absent, especially for `.dynsym`.
- Study notes: understand the split between pure-file parsing (`ELFFile`) and `ObjectFile` adaptation (`ELFObjectFile` below). Much of the defensive behavior lives here.
