# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/ObjCContainersChecker.cpp

Source group: `group-004995-03164a6d1085`
Grouped report: `Docs/researches/groups/group-004995-03164a6d1085_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/ObjCContainersChecker.cpp`
- Purpose: path-sensitive checker for `CFArrayGetValueAtIndex` out-of-bounds access using tracked array sizes.
- Important state: `ArraySizeMap` maps array symbol to a `DefinedSVal` size learned from `CFArrayCreate` or `CFArrayGetCount`.
- Key symbols: `addSizeInfo()`, `checkPostStmt(CallExpr)`, `checkPreStmt(CallExpr)`, `checkPointerEscape()`.
- Integration role: post-call modeling records sizes; pre-call checks bounds with `assumeInBoundDual`; pointer escape invalidates tracked sizes.
- Risks: only handles arrays with symbolized identities and known sizes; mutable arrays escaping are dropped; limited to specific CFArray APIs.
- Study notes: `checkPointerEscape()` comments acknowledge an imprecision around `CFMutableArrayRef` escaping as `CFArrayRef` due to typedef constness.
