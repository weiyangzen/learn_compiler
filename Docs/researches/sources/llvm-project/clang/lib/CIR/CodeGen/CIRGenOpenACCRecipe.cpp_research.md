# Research: sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenOpenACCRecipe.cpp

Source group: `group-004865-bbd87569709b`
Grouped report: `Docs/researches/groups/group-004865-bbd87569709b_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenOpenACCRecipe.cpp`
- Purpose: implements `OpenACCRecipeBuilderBase`, which synthesizes MLIR OpenACC recipe regions for `private`, `firstprivate`, and `reduction` handling in CIR.
- Important symbols:
  - `createRecipeBlock` builds region block signatures: main operand, optional second operand, then `acc.data_bounds` arguments.
  - `makeAllocaCopy`, `makeBoundsAlloca`, and `makeBoundsInit` construct/initialize shaped temporary storage for bounded arrays/pointers.
  - `createBoundsLoop` creates nested `cir.for`-style traversal over `acc.bounds`, leaving insertion inside the loop body for further emission.
  - `createInitRecipe`, `createFirstprivateRecipeCopy`, `createRecipeDestroySection`, `createReductionRecipeCombiner` populate the standard OpenACC recipe regions.
  - `convertReductionOp` maps Clang `OpenACCReductionOperator` to MLIR OpenACC reduction enums.
- Dependencies: heavily coupled to `CIRGenFunction`, `CIRGenBuilderTy`, CIR ops (`cir::AllocaOp`, `cir::PtrStrideOp`, `cir::LoadOp`, `cir::ScopeOp`), MLIR OpenACC bounds ops, and Clang AST types/decls.
- Integration role: this is the core lowering layer that bridges semantic OpenACC recipe analysis into reusable module-level MLIR recipe ops referenced by later OpenACC data/loop lowering.
- Risks:
  - Many paths explicitly `errorNYI`, notably VLAs, some default-init cases, non-constant array reductions, and missing combiner generation.
  - Several helpers intentionally do not preserve insertion points; callers must understand that contract.
  - Array/pointer bounds logic is nontrivial and relies on reversed type/bounds zipping plus cumulative element math; this is a likely bug surface.
- Study notes: follow the flow `createInitRecipe` -> bounds allocation/init -> optional destroy/copy/combiner. `createBoundsLoop` is the key utility reused by destroy, firstprivate copy, and reduction traversal.
