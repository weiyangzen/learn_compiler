# Research: sources/llvm-project/clang/include/clang/Sema/Scope.h

Source group: `group-004810-e96ed7debe46`
Grouped report: `Docs/researches/groups/group-004810-e96ed7debe46_research.md`

## `sources/llvm-project/clang/include/clang/Sema/Scope.h`
Purpose: transient parser scope model used for declaration visibility, control-flow properties, scope ancestry shortcuts, NRVO tracking, and MSVC mangling counters.

- Important symbols: `Scope`, `ScopeFlags`, `AddDecl`, `EnterLoopBody`, `EnterSwitchBody`, `containedInPrototypeScope`, `updateNRVOCandidate`, and `applyNRVO`.
- Configuration/encoding details: scope properties are bitflags with many language/extension modes (`OpenMP`, `OpenACC`, Objective-C, SEH, lambda, friend, type alias, class inheritance). The object caches direct links to important ancestors (`FnParent`, `BreakParent`, `ContinueParent`, `BlockParent`, `TemplateParamParent`, `DeclParent`) for fast semantic queries.
- Dependencies: AST decl/context nodes, diagnostics (`DiagnosticErrorTrap`), LLVM small containers, and `std::optional` for NRVO state.
- Integration role: parser pushes/pops `Scope` objects while parsing, and Sema uses them to answer “where am I?” questions: declaration containment, branch legality, lookup continuation, prototype depth, using-directives, and return-slot / NRVO eligibility.
- Risks: many invariants are encoded implicitly by `setFlags` and `Init`; stale parent shortcuts or wrong flags can cause subtle lookup/control-flow bugs; `NRVO` uses a tri-state optional+pointer encoding that requires careful interpretation.
- Study notes: read `ScopeFlags` first, then the ancestor-pointer fields, then `AddDecl`/NRVO methods. The class is optimized around fast queries during parse, not ownership of AST nodes.
