# Research: sources/llvm-project/clang/unittests/AST/AttrTest.cpp

Source group: `group-006105-e3ee82c7a4a7`
Grouped report: `Docs/researches/groups/group-006105-e3ee82c7a4a7_research.md`

## `sources/llvm-project/clang/unittests/AST/AttrTest.cpp`
- Purpose: tests attribute metadata/documentation and type-location placement for `AnnotateTypeAttr` and function-type-related attributes.
- Important symbols: helpers `getFunctionNode`, `getVariableNode`, and templated `AssertAnnotatedAs`; tests `Attr::getDocumentation`, `AnnotateType`, and `RegularKeywordAttribute`.
- Coverage: validates annotation placement through nested `TypeLoc` layers (`PointerTypeLoc`, `ArrayTypeLoc`, `MemberPointerTypeLoc`, `AutoTypeLoc`), attribute argument storage, function type loc preservation with macros/parentheses, and ObjC-specific `ns_returns_retained` handling.
- Dependencies/integration: uses AST matchers, tooling AST builds for C/C++/ObjC, `AnnotateTypeAttr`, and `AttributeCommonInfo` keyword-attribute classification.
- Risks/study notes: one test prints to `llvm::errs()` in a loop, which is noisy but intentional in visible code; function-type attribute coverage explicitly notes C/C++ limitations and uses ObjC as the observable case.
