# Research: sources/llvm-project/llvm/include/llvm/Support/OnDiskHashTable.h

Source group: `group-006236-e0573864522b`
Grouped report: `Docs/researches/groups/group-006236-e0573864522b_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/OnDiskHashTable.h`
- Purpose: full template implementation for building and reading chained on-disk hash tables, including optional iterable lookup support.
- Key symbols: `OnDiskChainedHashTableGenerator<Info>`, `OnDiskChainedHashTable<Info>`, `OnDiskIterableChainedHashTable<Info>`; `Info` contracts define hashing, key/data serialization, equality, and parsing.
- Dependencies/integration/risk: uses `Allocator`, `EndianStream`, `MathExtras`, alignment helpers, and `raw_ostream`; serialized format is little-endian and offset-based, with bucket table emitted after payload. Risks: caller must honor alignment/offset invariants, `Emit()` cannot write bucket data at offset 0, and correctness depends heavily on the user-supplied `Info` implementation matching the on-disk schema exactly.
