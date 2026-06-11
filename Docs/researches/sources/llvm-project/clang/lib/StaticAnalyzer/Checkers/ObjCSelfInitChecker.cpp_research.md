# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/ObjCSelfInitChecker.cpp

Source group: `group-004995-03164a6d1085`
Grouped report: `Docs/researches/groups/group-004995-03164a6d1085_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/ObjCSelfInitChecker.cpp`
- Purpose: path-sensitive checker for using or returning `self` in Objective-C initializers before assigning it from an initializer result.
- Important state: `SelfFlag` per symbol tracks `Self` and `InitRes` provenance; `CalledInit` notes that an init-like call occurred; `PreCallSelfFlags` carries flags across calls that may invalidate `self`.
- Key symbols: `checkPostObjCMessage()`, `checkPostStmt(ObjCIvarRefExpr)`, `checkPreStmt(ReturnStmt)`, `checkPreCall()/checkPostCall()`, `checkLocation()`, `checkBind()`, helpers `isSelfVar()`, `isInitMessage()`.
- Integration role: hooks both ObjC message modeling and generic loads/calls/binds to preserve provenance of `self` through initialization patterns.
- Risks: limited to init-family ObjC methods on `NSObject` subclasses; intentionally ignores `self` as message receiver to reduce false positives; arbitrary assignment to `self` disables further checking.
- Study notes: this checker is a provenance tracker, not a full object-lifetime model; the pre/post-call transfer is a notable workaround for helper-function-based initialization idioms.
