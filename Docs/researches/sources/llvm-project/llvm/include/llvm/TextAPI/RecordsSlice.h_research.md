# Research: sources/llvm-project/llvm/include/llvm/TextAPI/RecordsSlice.h

Source group: `group-006243-71d4991b28f5`
Grouped report: `Docs/researches/groups/group-006243-71d4991b28f5_research.md`

## `sources/llvm-project/llvm/include/llvm/TextAPI/RecordsSlice.h`
Purpose: per-target collection of extracted records plus binary attributes. Important symbols: `RecordsSlice`, record add/find methods for globals/ObjC entities, `visit`, nested `BinaryAttrs`, `getBinaryAttrs`, `copyString`, alias `Records`, and `convertToInterfaceFile`. Dependencies: allocator support, `FileTypes`, `PackedVersion`, `Record`, `RecordVisitor`, `Target`. Integration role: staging format between raw Mach-O parsing and `InterfaceFile` creation, keyed by one Darwin target triple. Risks/study notes: strings may need allocator-backed ownership via `copyString`; `empty()` is semantic, requiring no attrs and no records; record linkage/flags are upgradable in place through private helpers.
