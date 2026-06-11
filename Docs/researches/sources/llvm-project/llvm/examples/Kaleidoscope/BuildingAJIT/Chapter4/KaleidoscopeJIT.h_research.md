# Research: sources/llvm-project/llvm/examples/Kaleidoscope/BuildingAJIT/Chapter4/KaleidoscopeJIT.h

Source group: `group-006144-14c274a340a4`
Grouped report: `Docs/researches/groups/group-006144-14c274a340a4_research.md`

## `sources/llvm-project/llvm/examples/Kaleidoscope/BuildingAJIT/Chapter4/KaleidoscopeJIT.h`
Introduces a custom AST materialization layer on top of ORC. New visible types are `FunctionAST` forward integration hooks, `irgenAndTakeOwnership`, `KaleidoscopeASTMaterializationUnit`, and `KaleidoscopeASTLayer`; `KaleidoscopeJIT` adds `ASTLayer` and `addAST`, while `addModule` remains available for direct IR submission. Dependencies include ORC `MaterializationUnit` abstractions plus front-end cooperation through `FunctionAST::getName()` and IR handoff. Integration role: definitions can be registered as AST and only lowered to IR when materialized, moving laziness above the IR layer. Risks/study notes: `discard` is hard-failed as “not overridable”; AST layer assumes function-level symbol granularity only; correctness depends on `irgenAndTakeOwnership` renaming discipline to avoid stub/name clashes.
