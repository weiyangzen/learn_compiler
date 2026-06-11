# Research: sources/llvm-project/clang/lib/Analysis/CFG.cpp

Source group: `group-004844-446e6188af78`
Grouped report: `Docs/researches/groups/group-004844-446e6188af78_research.md`

## `sources/llvm-project/clang/lib/Analysis/CFG.cpp`
- Purpose: primary implementation of Clang’s AST-to-CFG lowering. It builds `CFG`, `CFGBlock`, CFG elements/terminators, implicit destructor/lifetime/scope markers, and debug/printing utilities.
- Important symbols: `CFGBuilder` is the core stateful reverse-AST walker; `AddStmtChoice` controls when subexpressions become block-level CFG statements; `LocalScope` models automatic variable scope stacks for dtors/lifetime/scope begin/end; `TryResult` caches tri-state boolean folding for branch pruning; `TempDtorContext` mirrors branch structure when inserting temporary destructors.
- Build/config knobs: behavior is heavily gated by `CFG::BuildOptions` flags such as `AddImplicitDtors`, `AddLifetime`, `AddScopes`, `AddTemporaryDtors`, `AddEHEdges`, `AddInitializers`, `AddVirtualBaseBranches`, `AddStaticInitBranches`, `PruneTriviallyFalseEdges`, `AddRichCXXConstructors`, and forced block-expression tracking via `forcedBlkExprs`.
- Dependencies: consumes Clang AST node classes extensively (`Stmt`, `Expr`, `Decl`, ObjC/C++/SEH/OpenMP nodes), `ConstructionContext` for rich constructor/call modeling, and LLVM containers/utilities (`DenseMap`, `SmallVector`, `SaveAndRestore`, `BumpPtrAllocator`, graph writer/printing support).
- Integration role: this is the substrate for downstream analyses. Companion files here rely on the block graph, terminators, loop targets, labels, synthetic `DeclStmt`s, and CFG element kinds created in this file.
- Risks/limitations visible here: several explicit `FIXME`/`NYS` paths exist, especially around `@finally`/`__finally`, lifetime extension correctness for temporaries bound through declarations, dependent/template/VLA edge cases, and exception modeling. A large amount of correctness depends on subtle ordering rules, especially for short-circuit logic, assignments, temporaries, and scope-change handling across `goto`/`break`/`continue`.
- Study notes: follow `buildCFG()` first, then the `Visit*` family for control-flow constructs (`If`, loops, `Switch`, try/catch), then temporary destruction (`VisitForTemporaries*`), then construction-context plumbing, and finally printing/query helpers like `isLinear()`, `isInevitablySinking()`, `getLastCondition()`, and `getTerminatorCondition()`.
