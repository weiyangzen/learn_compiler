# Research: sources/llvm-project/clang/unittests/AST/RecursiveASTVisitorTest.cpp

Source group: `group-006106-8eb2ac0a0f3c`
Grouped report: `Docs/researches/groups/group-006106-8eb2ac0a0f3c_research.md`

## `sources/llvm-project/clang/unittests/AST/RecursiveASTVisitorTest.cpp`
- Purpose: checks traversal ordering and nesting for selected `RecursiveASTVisitor` hooks.
- Important symbols: `ProcessASTAction` runs an injected callback; `CollectInterestingEvents` overrides `TraverseFunctionDecl`, `TraverseAttr`, `TraverseEnumDecl`, `TraverseTypedefTypeLoc`, `TraverseObjCInterfaceDecl`, `TraverseObjCProtocolDecl`, and `TraverseObjCProtocolLoc` to log start/end events.
- Dependencies/config: `tooling::runToolOnCode`, `llvm::unique_function`, gMock `ElementsAre`, and ObjC parsing via `.m` filename.
- Integration/risk/study notes: asserts that attributes are traversed inside function traversal, enum base typedefs are visited, and ObjC protocol references appear inside interface traversal; these tests are intentionally brittle to traversal-order changes.
