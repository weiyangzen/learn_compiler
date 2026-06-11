# Research: sources/llvm-project/llvm/lib/Support/IntEqClasses.cpp

Source group: `group-006387-4405701fe0bf`
Grouped report: `Docs/researches/groups/group-006387-4405701fe0bf_research.md`

## `sources/llvm-project/llvm/lib/Support/IntEqClasses.cpp`
- Purpose/integration: union-find for small integer equivalence classes with a post-build compression phase.
- Key symbols/deps/risks/study notes: `grow()` initializes singleton leaders, `join()` incrementally path-compresses while merging by smaller leader id, `findLeader()` walks parent links, `compress()` renumbers leaders densely into `[0, NumClasses)`, and `uncompress()` reconstructs leader pointers. API invariants are strict: `join/findLeader` assert if called after `compress()`, and `grow()` only before compression.
