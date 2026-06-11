# Research: sources/llvm-project/llvm/lib/DWARFLinker/Parallel/DIEAttributeCloner.h

Source group: `group-006318-d7f8f6082883`
Grouped report: `Docs/researches/groups/group-006318-d7f8f6082883_research.md`

## `sources/llvm-project/llvm/lib/DWARFLinker/Parallel/DIEAttributeCloner.h`
- Declares the parallel attribute-cloning API and the compact `AttributesInfo` struct shared with accelerator-record collection.
- Important symbols: `AttributesInfo`, `DIEAttributeCloner` constructors for `CompileUnit` and `TypeUnit`, `clone`, `finalizeAbbreviations`, `getOutOffset`, and internal state such as `FuncAddressAdjustment`, `VarAddressAdjustment`, `HasLocationExpressionAddress`, `PatchesOffsets`, `Use_DW_FORM_strp`.
- Configuration note: `Use_DW_FORM_strp` is forced for DWARF < 5 and also for type-unit cloning under multithreading, explicitly trading indexed-string compactness for deterministic ordering.
- Integration role: defines the per-DIE cloning contract used by the parallel linker: caller provides the output DIE shell and relocation context, and the cloner emits attributes plus later-fixup metadata.
- Risk/study note: `AttrInfo` is documented as non-concurrent state, which matters because the surrounding parallel architecture must give each cloner instance exclusive ownership of one DIE-clone operation.
