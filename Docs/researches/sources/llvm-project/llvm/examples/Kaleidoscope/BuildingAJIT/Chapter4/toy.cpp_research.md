# Research: sources/llvm-project/llvm/examples/Kaleidoscope/BuildingAJIT/Chapter4/toy.cpp

Source group: `group-006144-14c274a340a4`
Grouped report: `Docs/researches/groups/group-006144-14c274a340a4_research.md`

## `sources/llvm-project/llvm/examples/Kaleidoscope/BuildingAJIT/Chapter4/toy.cpp`
This chapter modifies the REPL/front-end to support AST-level lazy materialization. `FunctionAST` now exposes `getProto()` and `getName()`, and `irgenAndTakeOwnership` codegens a function, renames it with a suffix, transfers the current module/context into a `ThreadSafeModule`, then reinitializes fresh IR state. `HandleDefinition` stores a copy of the prototype in `FunctionProtos` and calls `TheJIT->addAST(std::move(FnAST))` instead of eagerly adding IR, while top-level expressions still go through direct IR/JIT execution. Risks/study notes: this splits ownership across AST cache, prototype table, and active module state; errors in lazy compilation become fatal via `report_fatal_error`.
