# Research: sources/llvm-project/llvm/include/llvm/IR/Metadata.h

Source group: `group-006215-ed410e17fc55`
Grouped report: `Docs/researches/groups/group-006215-ed410e17fc55_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/Metadata.h`
- Purpose: Main declaration header for LLVM metadata types, tracking/RAUW infrastructure, metadata/value bridging, alias-analysis metadata helpers, `MDNode` storage model, and named metadata.
- Important symbols/configuration:
  - `Metadata` is the root with compact packed fields: `SubclassID`, storage kind (`Uniqued`, `Distinct`, `Temporary`), and subclass data bits.
  - `MetadataKind` enum is generated from `Metadata.def`; `PoisonGeneratingIDs` marks metadata kinds with poison semantics.
  - `MetadataAsValue` bridges metadata into the `Value` hierarchy; `ValueAsMetadata` bridges values into metadata, with `ConstantAsMetadata` and `LocalAsMetadata` subclasses.
  - `MetadataTracking` and `ReplaceableMetadataImpl` implement RAUW/delete tracking for replaceable metadata.
  - `DebugValueUser` is a specialized tracker for debug metadata references.
  - `mdconst::*` helpers provide safe extraction of `Constant` subclasses from metadata operands.
  - `MDString`, `MDOperand`, `ContextAndReplaceableUses`, `DistinctMDOperandPlaceholder`, `NamedMDNode`, and `AliasScopeNode` are core utility/container types.
  - `MDNode` is the central tuple/node type with inline/coallocated vs large storage, temporary/distinct/uniqued lifecycle, resolution of forward references/cycles, operand mutation, and metadata merge helpers.
  - `MDTuple` is the generic variadic metadata tuple with hash-based uniquing and resize support for temporary/distinct nodes.
  - `AAMDNodes` packages alias-analysis-related metadata fields and provides shift/extend/merge/concat/adjust helpers.
- Dependencies: Broad IR/ADT surface: `Value`, `Constant`, `LLVMContext`, `ModuleSlotTracker`, `Type`, containers, casting, error handling.
- Integration role: This is the structural backbone for all metadata in LLVM IR, including debug info, alias analysis, profiling, and module-level metadata.
- Risks:
  - Temporary/distinct/uniqued transitions are subtle; misuse can leave unresolved cycles or stale tracking.
  - Many APIs assume strict ownership/lifetime invariants, especially around RAUW, placeholders, and temporary deletion.
  - `MDNode` storage logic is highly optimized and layout-sensitive.
- Study notes: Break study into layers: `Metadata` base, value bridge (`MetadataAsValue`/`ValueAsMetadata`), tracking (`MetadataTracking`/`ReplaceableMetadataImpl`), tuple/node storage (`MDNode`/`MDTuple`), then higher-level wrappers (`AAMDNodes`, `NamedMDNode`).
