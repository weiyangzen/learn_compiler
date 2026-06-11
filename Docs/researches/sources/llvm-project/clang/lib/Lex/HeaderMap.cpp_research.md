# Research: sources/llvm-project/clang/lib/Lex/HeaderMap.cpp

Source group: `group-004945-7cf63b13829a`
Grouped report: `Docs/researches/groups/group-004945-7cf63b13829a_research.md`

## `sources/llvm-project/clang/lib/Lex/HeaderMap.cpp`
- Purpose: reads and queries Apple-style headermap files, which act like case-insensitive include remapping tables.
- Important symbols/configuration: `HashHMapKey` implements the on-disk lookup hash; `HeaderMap::Create` validates size and header before constructing; `checkHeader`, `getBucket`, `getString`, `lookupFilename`, and `reverseLookupFilename` are the core parsing/query routines.
- Dependencies/integration: depends on `FileManager` for file buffers, `HeaderMapTypes.h` for binary layout, and LLVM byte-swap utilities for mixed-endian support; used by header search as an alternative include source.
- Risks/study notes: binary-format trust is bounded by header and string-table checks only; lookup uses linear probing until an empty bucket; reverse lookup lazily builds a cache from destination path to original key and does not surface ambiguity beyond last stored match.
