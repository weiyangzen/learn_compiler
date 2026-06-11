# Research: sources/llvm-project/llvm/include/llvm/IR/PassManager.h

Source group: `group-006216-c3638583c681`
Grouped report: `Docs/researches/groups/group-006216-c3638583c681_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/PassManager.h`
Purpose: main public API for the new pass manager and analysis manager infrastructure.

- Important symbols: `PassInfoMixin`/`RequiredPassInfoMixin`/`OptionalPassInfoMixin`, `AnalysisInfoMixin`, `PassManager<IRUnitT>`, `AnalysisManager<IRUnitT>`, inner/outer analysis manager proxies, `ModuleToFunctionPassAdaptor`, and utility passes like `RequireAnalysisPass`, `InvalidateAnalysisPass`, `InvalidateAllAnalysesPass`.
- `PassManager` stores a vector of type-erased passes and runs them sequentially over an IR unit while threading an analysis manager and extra arguments.
- `AnalysisManager` lazily runs analyses, caches results per IR-unit pointer, supports invalidation through an `Invalidator`, and requires explicit registration of analysis passes.
- The proxy classes encode cross-level analysis access rules: inner proxies own cleanup/invalidation of nested analysis managers; outer proxies expose only cached outer analyses to avoid recomputation and future concurrency hazards.
- `ModuleToFunctionPassAdaptor` is the composition bridge from function passes into module pipelines.
- Dependencies: `PassManagerInternal.h` supplies concept-model machinery; `Analysis.h` provides `PreservedAnalyses`; other support types include `DenseMap`, `TinyPtrVector`, and `TypeName`.
- Integration role: this header is the contract for almost all new-PM pipelines in LLVM IR.
- Risks: cache identity is pointer-based, so IR object lifetime and clearing matter; nested same-type pass managers are flattened intentionally, which changes semantics vs literal nesting; outer-analysis access from inner passes is deliberately restricted.
- Study notes: understand `PreservedAnalyses` and the proxy analyses first; most new-PM behavior follows from those two ideas.
