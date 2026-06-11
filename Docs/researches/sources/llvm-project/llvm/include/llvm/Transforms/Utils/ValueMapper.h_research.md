# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/ValueMapper.h

Source group: `group-006248-10661c8c3b9e`
Grouped report: `Docs/researches/groups/group-006248-10661c8c3b9e_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/ValueMapper.h`
- Purpose: generic remapping framework for cloning/linking IR values, constants, instructions, functions, and metadata.
- Important symbols: `ValueToValueMapTy`, `ValueMapTypeRemapper`, `ValueMaterializer`, `RemapFlags`, `ValueMapper`, plus convenience wrappers `MapValue`, `MapMetadata`, `RemapInstruction`, `RemapFunction`, `RemapDbgRecord`.
- Dependencies/config: depends on `ValueMap`, `WeakTrackingVH`, metadata support, and debug-record infrastructure. `RemapFlags` encode major policy knobs such as `RF_NoModuleLevelChanges`, `RF_IgnoreMissingLocals`, `RF_NullMapMissingGlobalValues`, `RF_ReuseAndMutateDistinctMDs`, `RF_DoNotRemapAtoms`, `RF_Importing`.
- Integration role: foundational utility for IR cloning, linking, importing, and metadata rewriting; `schedule*()` APIs show it also supports deferred/lazy remapping workflows.
- Risks: flags compose nontrivially; comments explicitly warn that some APIs ignore some flags, and `RF_NullMapMissingGlobalValues` is illegal with `RF_IgnoreMissingLocals`. `ValueMaterializer` callbacks cannot recursively call top-level mapping APIs.
- Study notes: this header is unusually rich in contract documentation; the top-level inline wrappers are thin facades over a stateful `ValueMapper` instance with hidden `pImpl`.
