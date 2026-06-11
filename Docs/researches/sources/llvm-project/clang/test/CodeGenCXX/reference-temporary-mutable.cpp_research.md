# Research: sources/llvm-project/clang/test/CodeGenCXX/reference-temporary-mutable.cpp

Source group: `group-005794-ac6c95118eb8`
Grouped report: `Docs/researches/groups/group-005794-ac6c95118eb8_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/reference-temporary-mutable.cpp`
Checks that lifetime-extended temporaries with mutable state are emitted as `internal global`, never `internal constant`, even when bound through `const` references. Key cases are `WithMutable` and binding directly to a mutable member; risk is readonly placement of writable backing storage.
