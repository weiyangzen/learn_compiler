# Research: sources/llvm-project/clang/lib/CIR/Dialect/Transforms/TargetLowering.cpp

Source group: `group-004869-351d0234c790`
Grouped report: `Docs/researches/groups/group-004869-351d0234c790_research.md`

## `sources/llvm-project/clang/lib/CIR/Dialect/Transforms/TargetLowering.cpp`
- Purpose: implements `TargetLoweringPass`, which rewrites CIR types/attrs from language-level address spaces to target address spaces and converts sync-scope attrs for memory/atomic ops.
- Important symbols/configuration: `CIRGenericTargetLoweringPattern` clones arbitrary regionless ops with converted operand/result types and `TypeAttr`s; specialized patterns handle `cir::GlobalOp` addr-space attrs and `cir::FuncOp` signatures; `prepareTargetLoweringTypeConverter` lowers `PointerType`, `ArrayType`, and `FuncType`.
- Dependencies/integration: creates a `LowerModule`, fetches `TargetLoweringInfo`, walks load/store/atomic ops to rewrite `"sync_scope"`, then runs MLIR partial conversion with dynamic legality over the CIR dialect; this is the first target-aware shaping step in the CIR pass pipeline.
- Risks: generic pattern refuses ops with regions, so region-bearing ops need dedicated patterns or pre-legal types; correctness depends on `TargetLoweringInfo` mappings and on attr/type staying synchronized; if `createLowerModule` fails, the pass only warns and skips work.
- Study notes: the most important detail is that `GlobalOp` address space is not embedded in its symbol type, so it needs separate rewriting; the pass is intentionally conservative and only lowers address-space-bearing types.
