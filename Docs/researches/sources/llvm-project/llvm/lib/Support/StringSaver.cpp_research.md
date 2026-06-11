# Research: sources/llvm-project/llvm/lib/Support/StringSaver.cpp

Source group: `group-006389-6ea5993a0c73`
Grouped report: `Docs/researches/groups/group-006389-6ea5993a0c73_research.md`

## `sources/llvm-project/llvm/lib/Support/StringSaver.cpp`
- Implements allocator-backed string preservation (`StringSaver`) and deduplicating preservation (`UniqueStringSaver`).
- `save(StringRef)` copies bytes plus a NUL terminator into the provided allocator; `save(const Twine &)` materializes through `SmallString<128>` first; `UniqueStringSaver` interns through a set before storing.
- Risks/study notes: returned `StringRef`s are only valid for allocator lifetime; deduplication reduces repeated storage but adds set-lookup overhead and depends on replacing set entries with allocator-owned equivalents.
