# Research: sources/llvm-project/llvm/include/llvm/CodeGen/NonRelocatableStringpool.h

Source group: `group-006177-07a027578930`
Grouped report: `Docs/researches/groups/group-006177-07a027578930_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/NonRelocatableStringpool.h`
- Purpose: string table for debug/codegen use cases that only need stable offsets, not relocations.
- Important symbols: `NonRelocatableStringpool`, `getEntry`, `getStringOffset`, `internString`, `getEntriesForEmission`, `CurrentEndOffset`; strong-type wrappers `UniquingStringPool` and `OffsetsStringPool`.
- Dependencies: `DwarfStringPoolEntry`, `StringMap`, `BumpPtrAllocator`.
- Integration role: supports emission of string tables where strings are uniqued/interned locally and later emitted by offset order.
- Risks: `internString` and `getStringOffset` differ intentionally; only strings inserted for emission appear in `getEntriesForEmission`.
- Study notes: the strong-type aliases are there to prevent mixing pools at call sites, which is a notable API-hardening choice.
