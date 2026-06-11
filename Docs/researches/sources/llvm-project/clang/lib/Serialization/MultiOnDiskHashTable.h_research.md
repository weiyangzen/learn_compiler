# Research: sources/llvm-project/clang/lib/Serialization/MultiOnDiskHashTable.h

Source group: `group-004989-3132de128993`
Grouped report: `Docs/researches/groups/group-004989-3132de128993_research.md`

## `sources/llvm-project/clang/lib/Serialization/MultiOnDiskHashTable.h`
- Purpose: header-only merged on-disk hash table that can overlay multiple serialized tables from different files and optionally condense them into one in-memory merged view.
- Important symbols/configuration: template `MultiOnDiskHashTable<Info>` with `OnDiskTable`, `MergedTable`, `PendingOverrides`; `find()`, `findAll()`, `add()`, `condense()`; writer companion `MultiOnDiskHashTableGenerator<ReaderInfo, WriterInfo>`.
- Dependencies: LLVM `OnDiskHashTable`, endian helpers, `PointerUnion`, `TinyPtrVector`, `DenseMap`, `DenseSet`, plus `Info`-supplied hooks like `ReadFileRef`, `ReadDataInto`, `MergeDataInto`, `MaxTables`.
- Integration role: supports incrementally distributed hash-table storage where newer merged tables can override older file-backed tables without eagerly rewriting everything.
- Risks: implementation knowingly relies on on-disk hash table layout details (`ReadKeyDataLength` + raw pointer arithmetic); override removal and condensation are manual-memory operations; correctness depends heavily on `Info` traits being consistent across reader/writer sides.
- Study notes: the override protocol is encoded in a small header ahead of the chained-hash payload: bucket offset, count of overridden files, then serialized file refs.
