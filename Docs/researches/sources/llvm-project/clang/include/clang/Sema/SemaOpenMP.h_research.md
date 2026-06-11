# Research: sources/llvm-project/clang/include/clang/Sema/SemaOpenMP.h

Source group: `group-004812-6b312b24d08c`
Grouped report: `Docs/researches/groups/group-004812-6b312b24d08c_research.md`

## `sources/llvm-project/clang/include/clang/Sema/SemaOpenMP.h`
Declares Clang’s OpenMP semantic-analysis surface: directive/clause builders, declare target / declare variant / assumes handling, loop canonicalization, capture and DSA state, and device-vs-host deferred diagnostics. Key state carriers are `DeclareTargetContextInfo`, `OpenMPVarListDataTy`, `LoopAnalysis` / `LoopSequenceAnalysis`, and `OMPDeclareVariantScope`; the class also owns multiple nesting stacks (`DeclareTargetNesting`, `OMPDeclareVariantScopes`, assume scopes, DSA stack). Dependencies are the OpenMP AST nodes (`ExprOpenMP.h`, `OpenMPClause.h`, `StmtOpenMP.h`), OpenMP kind enums/constants, and core `Sema`; integration-wise this is the parser-facing API that turns pragmas into AST plus semantic bookkeeping. Main risks are high statefulness, many near-duplicate directive entry points, and correctness sensitivity around capture levels, delayed diagnostics, and loop transformations; study it by grouping APIs into phases: pragma scope setup, clause construction, directive construction, and persistent nesting state.
