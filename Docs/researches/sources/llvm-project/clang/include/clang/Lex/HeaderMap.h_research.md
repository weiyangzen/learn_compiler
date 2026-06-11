# Research: sources/llvm-project/clang/include/clang/Lex/HeaderMap.h

Source group: `group-004804-f865b18f7c10`
Grouped report: `Docs/researches/groups/group-004804-f865b18f7c10_research.md`

## `sources/llvm-project/clang/include/clang/Lex/HeaderMap.h`
- Purpose: declares support for Apple header maps, a compact include indirection format behaving like a directory of symlinks.
- Key symbols: `HeaderMapImpl` owns the backing `MemoryBuffer`, byte-swap state, and reverse lookup cache; `HeaderMap` is the public wrapper with factory `Create`.
- Core API: `checkHeader`, `forEachKey`, `lookupFilename`, `reverseLookupFilename`, `getFileName`, and `dump`.
- Dependencies/integration: depends on `HeaderMapTypes.h`, LLVM `MemoryBuffer`, `StringMap`, and `FileManager`; `DirectoryLookup` and `HeaderSearch` consume `HeaderMap` during include resolution.
- Risks/study notes: returned `StringRef`s are buffer-backed; byte order handling is explicit, so malformed or cross-endian files are an important implementation concern not shown here.
