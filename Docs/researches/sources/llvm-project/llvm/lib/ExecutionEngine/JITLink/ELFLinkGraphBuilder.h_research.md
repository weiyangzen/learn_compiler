# Research: sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/ELFLinkGraphBuilder.h

Source group: `group-006332-235fce3fb8b3`
Grouped report: `Docs/researches/groups/group-006332-235fce3fb8b3_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/ELFLinkGraphBuilder.h`
- Purpose: shared ELF-to-`LinkGraph` construction layer. `ELFLinkGraphBuilderBase` manages common/debug sections; templated `ELFLinkGraphBuilder<ELFT>` does generic ELF section/symbol graphification and delegates relocation decoding to target subclasses.
- Important symbols/config: `buildGraph()` enforces `ET_REL` only, then runs `prepare()`, `graphifySections()`, `graphifySymbols()`, `addRelocations()`. `setProcessDebugSections` gates DWARF section inclusion. `excludeSection`, `makeTargetFlags`, and `getRawOffset` are target hooks.
- Dependencies: `llvm::object::ELFFile`, `LinkGraph`, `Section`, `Block`, `Symbol`, `orc::MemProt/MemLifetime`, `Expected/Error`, and target-specific edge-name callbacks passed into the constructor.
- Integration role: foundational builder reused by all ELF backends in this batch. It normalizes section permissions/lifetimes, creates content/zero-fill blocks, materializes common symbols, handles extended symbol tables (`SHT_SYMTAB_SHNDX`), and provides `forEachRel/forEachRelaRelocation` helpers for architecture code.
- Risks: multiple same-named sections with conflicting permissions hard-error; symbols extending past containing block hard-error; hidden/internal visibility handling is incomplete (`STV_DEFAULT` preemptibility FIXME); unnamed temporary symbols are handled specially but only when subclasses opt into flags/offset rewriting.
- Study notes: watch the distinction between ELF section index space and `GraphBlocks`; only `SHF_ALLOC` sections are guaranteed meaningful at runtime, while non-alloc sections get `NoAlloc` lifetime but still may exist in the graph.
