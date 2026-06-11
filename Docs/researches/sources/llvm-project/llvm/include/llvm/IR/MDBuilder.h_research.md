# Research: sources/llvm-project/llvm/include/llvm/IR/MDBuilder.h

Source group: `group-006215-ed410e17fc55`
Grouped report: `Docs/researches/groups/group-006215-ed410e17fc55_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/MDBuilder.h`
- Purpose: Convenience builder for constructing common metadata nodes with stable schemas.
- Important symbols/configuration:
  - Holds only `LLVMContext &Context`; all products are context-owned metadata.
  - Branch-weight helpers expose canonical bias constants: `kLikelyBranchWeight = (1U << 20) - 1`, `kUnlikelyBranchWeight = 1`.
  - Covers many metadata families: FP math, profiling, function entry counts/imports, range metadata, callback encoding, RTTI prologue, PC sections, LLVM stats, TBAA/alias scopes, irreducible loop header weights.
  - `createAnonymousAARoot`/`createAnonymousAliasScope*` return distinct non-uniqued AA roots/scopes; named roots/scopes can be uniqued.
  - TBAA support is extensive: scalar/struct/type nodes, access tags, mutable tag conversion.
- Dependencies: `DenseSet`, `SmallVector`, `StringRef`, `GlobalValue::GUID`, `APInt`, `Constant`, `Function`, metadata node classes.
- Integration role: Centralizes metadata schema construction so frontends/passes do not manually assemble ad hoc tuples.
- Risks:
  - Metadata encodings here are semantic contracts with optimizers/codegen; malformed combinations can silently degrade or corrupt analyses.
  - Anonymous vs named AA/TBAA nodes have different identity/uniquing behavior.
- Study notes: Pair this with `Metadata.h` and users of `MDBuilder` in frontends/passes to understand exact node operand layouts.
