# Research: sources/llvm-project/llvm/lib/IR/Metadata.cpp

Source group: `group-006352-19aa634f9542`
Grouped report: `Docs/researches/groups/group-006352-19aa634f9542_research.md`

## `sources/llvm-project/llvm/lib/IR/Metadata.cpp`
Purpose: core implementation of LLVM IR metadata objects, metadata/value bridging, attachment storage, and metadata merge/normalization helpers. Important symbols: `MetadataAsValue`, `ValueAsMetadata`, `MetadataTracking`, `ReplaceableMetadataImpl`, `MDString`, `MDNode`, `NamedMDNode`, and `Value`/`Instruction` metadata APIs; notable configuration hooks are `ProfcheckDisableMetadataFixes` and special handling of `MD_dbg`/`MD_DIAssignID`.
Dependencies/integration: tightly coupled to `LLVMContextImpl` stores, debug-info classes, `MDBuilder`, profile metadata utilities, and `Metadata.def`-driven subclass dispatch. Risks/study notes: many paths depend on RAUW ordering, unresolved-node state, and uniquing collisions; debug metadata salvage, `DIArgList`, self-references, and attachment recycling are the fragile areas to trace first.
