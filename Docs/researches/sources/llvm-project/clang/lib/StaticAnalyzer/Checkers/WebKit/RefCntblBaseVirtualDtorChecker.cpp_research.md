# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/WebKit/RefCntblBaseVirtualDtorChecker.cpp

Source group: `group-004999-0fa1b85140d2`
Grouped report: `Docs/researches/groups/group-004999-0fa1b85140d2_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/WebKit/RefCntblBaseVirtualDtorChecker.cpp`
- Purpose: flags publicly inherited reference-countable base classes that lack virtual destructors when used as polymorphic bases in WebKit-style refcount hierarchies.
- Important symbols: `RefCntblBaseVirtualDtorChecker`, `DerefFuncDeleteExprVisitor`, `isClassWithSpecializedDelete`, `reportBug`.
- Dependencies: AST inheritance queries, `ASTUtils`, `PtrTypesSemantics`, custom statement visitor over `deref` bodies to detect specialized delete patterns.
- Integration role: TU-wide class analysis that first collects CRTP/exemption information, then inspects each user-defined class’s public bases for `ref`/`deref` semantics and destructor requirements.
- Risks: specialized-delete detection is heuristic and body-dependent; inconclusive template instantiations return `std::nullopt` and suppress reporting; only public/struct-default-public inheritance paths are considered.
- Study notes: bases named `WTF::NoVirtualDestructorBase` are exempt; CRTP-style bases are filtered out during the initial traversal; a base with a `deref` implementation that deletes the derived specialization is also exempted.
