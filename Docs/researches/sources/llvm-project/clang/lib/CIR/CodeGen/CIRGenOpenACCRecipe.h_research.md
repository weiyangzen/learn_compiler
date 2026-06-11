# Research: sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenOpenACCRecipe.h

Source group: `group-004865-bbd87569709b`
Grouped report: `Docs/researches/groups/group-004865-bbd87569709b_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenOpenACCRecipe.h`
- Purpose: declares the OpenACC recipe builder framework and the templated `OpenACCRecipeBuilder<RecipeTy>` frontend that memoizes or creates module-level recipe ops.
- Important symbols:
  - `OpenACCRecipeBuilderBase` owns the low-level region-building helpers.
  - `OpenACCRecipeBuilder<RecipeTy>::getOrCreateRecipe` is the main entry point; it looks up an existing symbol in the module or emits a new recipe op.
  - `getRecipeName` encodes recipe kind, optional bounds count, and mangled canonical base type into a stable symbol name.
- Dependencies: `CIRGenFunction`, `CIRGenCXXABI`, Clang AST/OpenACC enums, MLIR OpenACC recipe ops, and `OpenACCReductionRecipe::CombinerRecipe`.
- Integration role: centralizes recipe symbol construction and ensures identical recipes are reused instead of duplicated across uses.
- Risks:
  - Template logic currently only recognizes `PrivateRecipeOp`, `FirstprivateRecipeOp`, and `ReductionRecipeOp`; new recipe kinds require explicit extension.
  - Destroy regions are only emitted when `origType.isDestructedType()`, so lifecycle correctness depends on Clang type classification.
- Study notes: the header captures the control flow more clearly than the `.cpp`: private and reduction both emit init, firstprivate emits init without init-expr plus a copy region, reductions also emit combiner.
