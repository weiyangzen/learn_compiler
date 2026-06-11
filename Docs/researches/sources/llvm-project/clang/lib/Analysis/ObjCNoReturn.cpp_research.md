# Research: sources/llvm-project/clang/lib/Analysis/ObjCNoReturn.cpp

Source group: `group-004848-71869d561778`
Grouped report: `Docs/researches/groups/group-004848-71869d561778_research.md`

## `sources/llvm-project/clang/lib/Analysis/ObjCNoReturn.cpp`
- Purpose: identifies Objective-C messages that should be treated as non-returning even when headers lack explicit noreturn annotations.
- Important symbols: recursive `isSubclass()`, cached selectors `RaiseSel` and `NSExceptionInstanceRaiseSelectors`, and `ObjCNoReturn::isImplicitNoReturn()`.
- Dependencies: Objective-C AST nodes (`ObjCMessageExpr`, `ObjCInterfaceDecl`), `ASTContext` identifier/selector tables.
- Integration role: supplies a domain-specific noreturn heuristic for analysis paths involving Cocoa exception APIs.
- Risks: hardcoded selector/class knowledge can drift from platform APIs; instance-message handling treats any `-raise` selector as noreturn without checking the receiver class; only a small set of exception-style selectors is modeled.
- Study notes: constructor precomputes selectors once from `ASTContext`, so later checks are cheap pointer/selector comparisons.
