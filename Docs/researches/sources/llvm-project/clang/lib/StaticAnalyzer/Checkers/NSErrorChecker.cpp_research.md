# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/NSErrorChecker.cpp

Source group: `group-004994-1ef8691d7040`
Grouped report: `Docs/researches/groups/group-004994-1ef8691d7040_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/NSErrorChecker.cpp`
- Purpose: bundles Apple-convention checks around `NSError**`/`CFErrorRef*`: void-return APIs that take error out-parameters, plus null-dereference risks when storing through such out-parameters.
- Important symbols: `NSErrorMethodChecker`, `CFErrorFunctionChecker`, and checker family `NSOrCFErrorDerefChecker`; program-state traits `NSErrorOut` and `CFErrorOut`; helper predicates `IsNSError()` and `IsCFError()`.
- Dependencies/integration: mixes AST-only declaration validation with path-sensitive `check::Location` and `ImplicitNullDerefEvent` handling. The deref checker tags symbols loaded from stack argument regions, then reports later if a store goes through a possibly null out-parameter.
- Configuration/registration: macro-based registration combines multiple frontend pieces under the user-facing `NSError` and `CFError` checker names.
- Risks/study notes: the flow-sensitive part depends on recovering parameter types from `SVal`/stack regions and on implicit-null-deref event dispatch from other engine code. It is convention-driven, not semantic proof of API misuse.
