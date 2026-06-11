# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/CXXDeleteChecker.cpp

Source group: `group-004990-3274520ac26e`
Grouped report: `Docs/researches/groups/group-004990-3274520ac26e_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/CXXDeleteChecker.cpp`
- Purpose: two C++ delete-related checkers built on a shared `CXXDeleteChecker` base: deleting polymorphic objects through a base pointer without a virtual destructor, and array-delete through an incorrect base type.
- Important symbols/config: `CXXDeleteChecker::checkPreStmt` filters `CXXDeleteExpr` to built-in `delete`/`delete[]`, extracts `TypedValueRegion` and `SymbolicRegion`, then dispatches to `checkTypedDeleteExpr`. `PtrCastVisitor` adds a path note at the cast site that converted derived-to-base.
- Dependencies: analyzer pre-statement hook, `MemRegion` type information, `BugReporterVisitor`, and C++ AST type APIs like `getAsCXXRecordDecl()`, `isDerivedFrom()`, and destructor virtuality.
- Integration role: path-sensitive delete validation with notes that explain where the problematic base conversion occurred, which is stronger than simple frontend warnings because it compares dynamic and static types at destruction time.
- Risks: only works when the deleted expression resolves to a typed base region backed by a symbolic derived region. Reference-type caveats are called out in `PtrCastVisitor`. If type definitions are absent, or region recovery fails, the checker silently skips.
- Study notes: the two concrete subclasses differ only in predicate/message generation; the shared structure is minimal and easy to trace.
