# Research: sources/llvm-project/clang/test/CodeGenCXX/no-unique-address-2.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/no-unique-address-2.cpp`
Purpose: verifies move-construction of a type with `[[no_unique_address]]` members only bulk-copies the truly overlapping trivial bytes and separately moves non-trivial zero-sized members. Key symbols are `TriviallyCopyable`, `NonTriviallyCopyable`, and `Foo`. Dependencies/integration: C++20 layout plus special-member synthesis. Risks/study notes: exact memcpy size `4` is the point: only `int i` is trivially copied.
