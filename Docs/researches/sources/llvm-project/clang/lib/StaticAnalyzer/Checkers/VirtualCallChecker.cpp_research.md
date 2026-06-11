# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/VirtualCallChecker.cpp

Source group: `group-004999-0fa1b85140d2`
Grouped report: `Docs/researches/groups/group-004999-0fa1b85140d2_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/VirtualCallChecker.cpp`
- Purpose: warns on virtual dispatch during construction/destruction, distinguishing pure virtual UB from non-pure calls that silently bypass dynamic dispatch.
- Important symbols: `VirtualCallChecker`, `ObjectState`, `CtorDtorMap`, `PureChecker`, `ImpureChecker`, `ShowFixIts`, `isVirtualCall`, `registerCtorDtorCallInState`.
- Dependencies: `CXXMemberCall`, `CallExpr`, `CXXMethodDecl`, `FinalAttr`, checker family callbacks `BeginFunction`, `EndFunction`, `PreCall`.
- Integration role: constructor/destructor entry records `this` region in `CtorDtorMap`; member-call handling checks whether the receiver region is currently under construction/destruction and emits a bug accordingly.
- Risks: fix-it insertion of `Base::` is explicitly approximate and may be wrong for indirect callees; region tracking is keyed on `this` memregion and assumes stable identity through the relevant stack frame.
- Study notes: `isVirtualCall` suppresses warnings for qualified calls, `final` methods/classes, and calls on bases whose best dynamic class is marked `final`; pure calls get fatal error nodes, impure calls non-fatal ones.
