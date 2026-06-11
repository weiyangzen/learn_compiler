# Research: sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/RuntimeDyldMachO.cpp

Source group: `group-006339-620cba4c5685`
Grouped report: `Docs/researches/groups/group-006339-620cba4c5685_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/RuntimeDyldMachO.cpp`
- Purpose: shared Mach-O runtime-dyld implementation pieces, including object-info plumbing, common relocation helpers, EH-frame rewriting, pointer-table population, and architecture factory selection.
- Important symbols/configuration: `LoadedMachOObjectInfo`; `memcpyAddend`; `processScatteredVANILLA`; `getRelocationValueRef`; `makeValueAddendPCRel`; `populateIndirectSymbolPointersSection`; `RuntimeDyldMachO::create`.
- Dependencies: Mach-O object APIs (`MachOObjectFile`, `MachO::any_relocation_info`, dysymtab/section access), `LoadedObjectInfoHelper`, and target subclasses in `Targets/`.
- Integration role: provides reusable logic used by all Mach-O targets, especially scattered relocation handling and post-load EH-frame fixups via `RuntimeDyldMachOCRTPBase`.
- Risks: Mach-O addend extraction and scattered relocation processing depend on object-image addresses, not just load addresses. EH-frame registration mutates emitted FDE data in-place, so delta calculations must stay consistent with section mapping.
- Study notes: the CRTP base is important: `finalizeLoad` forces `__text`, `__eh_frame`, and `__gcc_except_tab` emission before target-specific finalization, then `registerEHFrames` patches FDE references using object-vs-memory deltas.
