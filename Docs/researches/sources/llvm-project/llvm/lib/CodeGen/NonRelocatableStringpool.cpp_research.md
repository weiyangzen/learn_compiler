# Research: sources/llvm-project/llvm/lib/CodeGen/NonRelocatableStringpool.cpp

Source group: `group-006297-f6d05d29e448`
Grouped report: `Docs/researches/groups/group-006297-f6d05d29e448_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/NonRelocatableStringpool.cpp`
Purpose: implements a non-relocatable DWARF string pool that assigns stable indices and byte offsets to strings without using relocation-backed symbols.

Important symbols/configuration: `getEntry` interns/updates an entry, assigning `Index`, `Offset`, `Symbol=nullptr`, and bumping `CurrentEndOffset` by `S.size() + 1`; `internString` inserts a non-indexed placeholder entry; `getEntriesForEmission` filters indexed entries and sorts them by `Index`.

Dependencies: uses the `DwarfStringPoolEntry`/`DwarfStringPoolEntryRef` types from the corresponding header and LLVM ADT containers/sort.

Integration role: supports debug-info emission where string data is laid out directly and consumers need deterministic offsets/order for emission.

Risks: offset/index assignment only happens when `getEntry` is called; `internString` alone does not make an entry emit-ready. Re-lookup of a non-indexed entry upgrades it, so caller ordering affects final index order.

Study notes: the indexing contract is simple: first indexed use determines both stable order and physical offset. `getEntriesForEmission` is the authoritative emission list.
