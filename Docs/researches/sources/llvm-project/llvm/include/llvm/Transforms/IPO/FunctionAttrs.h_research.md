# Research: sources/llvm-project/llvm/include/llvm/Transforms/IPO/FunctionAttrs.h

Source group: `group-006244-73838c58387e`
Grouped report: `Docs/researches/groups/group-006244-73838c58387e_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/IPO/FunctionAttrs.h`
- Purpose: public API for interprocedural function-attribute inference and propagation in regular modules and ThinLTO summaries.
- Important symbols: `computeFunctionBodyMemoryAccess`, `thinLTOPropagateFunctionAttrs`, `PostOrderFunctionAttrsPass`, `ReversePostOrderFunctionAttrsPass`, `NoRecurseLTOInferencePass`.
- Dependencies/integration: mixes AA-based per-function reasoning, CGSCC postorder traversal (`LazyCallGraph::SCC`), module-wide reverse-postorder propagation, and ThinLTO summary/index propagation.
- Risks/study notes: this header exposes several different inference phases because attribute deduction is not one-pass; `PostOrderFunctionAttrsPass(bool SkipNonRecursive)` shows explicit control over recursion-focused behavior, and summary propagation depends on `isPrevailing` correctness.
