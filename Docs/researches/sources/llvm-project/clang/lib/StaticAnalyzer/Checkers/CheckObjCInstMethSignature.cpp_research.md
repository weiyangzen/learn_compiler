# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/CheckObjCInstMethSignature.cpp

Source group: `group-004990-3274520ac26e`
Grouped report: `Docs/researches/groups/group-004990-3274520ac26e_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/CheckObjCInstMethSignature.cpp`
- Purpose: flow-insensitive check that a subclass implementation does not redefine an inherited instance method with an incompatible return type.
- Important symbols/config: `AreTypesCompatible` treats pointer-vs-pointer return types as compatible without deeper subtype checks; `CompareReturnTypes` emits the report; `CheckObjCInstMethSignature` builds a `DenseMap<Selector, ObjCMethodDecl*>` for subclass instance methods and walks superclasses.
- Dependencies: ObjC AST hierarchy (`ObjCImplementationDecl`, `ObjCInterfaceDecl`, `ObjCMethodDecl`), `ASTContext::typesAreCompatible`, and `BugReporter`.
- Integration role: class-hierarchy audit at AST time, independent of path sensitivity.
- Risks: only return types are checked; parameter types and pointer subtype correctness are intentionally skipped. Because all pointer return types are treated as compatible, it may miss real API contract violations in pointer hierarchies.
- Study notes: this checker is small and deterministic. The main limitation is the simplified compatibility test, documented directly in `AreTypesCompatible`.
