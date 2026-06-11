# Research: sources/llvm-project/llvm/lib/Analysis/Local.cpp

Source group: `group-006256-4d32e8966c86`
Grouped report: `Docs/researches/groups/group-006256-4d32e8966c86_research.md`

## `sources/llvm-project/llvm/lib/Analysis/Local.cpp`
- Purpose: implements `llvm::emitGEPOffset`, a helper that materializes the byte offset of a `getelementptr` as IR instead of keeping it implicit in pointer arithmetic.
- Important symbols: `emitGEPOffset(IRBuilderBase*, const DataLayout&, User *GEP, bool NoAssumptions)`; local `AddOffset` lambda accumulates scaled indices into one integer/vector offset. It preserves `nuw/nsw` when safe, but suppresses them if `NoAssumptions` is set.
- Dependencies: relies on `GEPOperator`, `gep_type_iterator`, `DataLayout`, `StructLayout`, `IRBuilder` integer/vector builders, and `TypeSize`. It handles scalar and vector index types.
- Integration role: shared low-level utility for analyses/transforms that need a canonical offset expression from a GEP, including struct-field offsets, element scaling, and vector splatting for vector GEP arithmetic.
- Risks: correctness depends on `DataLayout` and exact GEP typing; scalable/non-unit type sizes are represented via `CreateTypeSize`, so downstream passes must understand that form. Wrap flags are optimistic only when taken from the original GEP and can be suppressed.
- Study notes: follow the loop over GEP operands in lockstep with `gep_type_iterator`; the key cases are constant struct indices, scalar-to-vector splat, integer cast to the index type, and multiplication by sequential element stride.
