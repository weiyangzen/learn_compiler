# Research: sources/llvm-project/llvm/include/llvm/ADT/StringTable.h

Source group: `group-006155-134b27f98158`
Grouped report: `Docs/researches/groups/group-006155-134b27f98158_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/StringTable.h`
- Purpose: immutable packed table of null-terminated strings addressed by integer offsets, useful for relocation-friendly global data.
- Important symbols: `StringTable::Offset` typed wrapper around `unsigned`; constructor asserts table starts with `'\0'` and ends with `'\0'`; `operator[]`/`getCString` decode offsets; nested `Iterator` walks strings by stepping `size()+1`.
- Dependencies/integration: depends only on `StringRef` and iterator facade support.
- Risks: offsets are unchecked beyond asserts; `end()` is represented as offset `size()-1`, relying on the final required null byte; table contents must remain valid for the lifetime of derived `StringRef`s.
- Study notes: the offset-0-empty-string invariant is the main design point, enabling zero-initialized offsets to mean empty strings.
