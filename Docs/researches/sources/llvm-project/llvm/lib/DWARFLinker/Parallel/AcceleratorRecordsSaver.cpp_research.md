# Research: sources/llvm-project/llvm/lib/DWARFLinker/Parallel/AcceleratorRecordsSaver.cpp

Source group: `group-006318-d7f8f6082883`
Grouped report: `Docs/researches/groups/group-006318-d7f8f6082883_research.md`

## `sources/llvm-project/llvm/lib/DWARFLinker/Parallel/AcceleratorRecordsSaver.cpp`
- Parallel-linker helper that records accelerator-table entries after a DIE has been cloned, for both normal compile units and artificial type units.
- Important symbols: local `hashFullyQualifiedName`, `save`, `saveObjC`, `getDefiningParentOutOffset`, `saveNameRecord`, `saveNamespaceRecord`, `saveObjCNameRecord`, `saveTypeRecord`.
- Logic mirrors classic behavior: names/types/namespaces/ObjC selectors are derived from `AttributesInfo` plus recursive reference chasing through `DW_AT_specification` / `DW_AT_abstract_origin`; type records compute a fully qualified-name hash.
- Integration role: bridges cloned parallel-linker DIEs into later accelerator-table emission by storing normalized records on `OutUnit`.
- Risks: parent offset derivation only uses the immediate non-declaration parent and intentionally does not search higher surviving ancestors; artificial type-unit parent handling is still TODO and uses placeholder offsets (`0xbaddef`); records depend on prior attribute extraction populating `AttrInfo` correctly.
- Study notes: `finiteLoop` is used when chasing references to guard against malformed cycles, and ObjC selector splitting reuses shared DWARFLinker utilities for selector/class/method variants.
