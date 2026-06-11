# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/WebKit/RawPtrRefCallArgsChecker.cpp

Source group: `group-004999-0fa1b85140d2`
Grouped report: `Docs/researches/groups/group-004999-0fa1b85140d2_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/WebKit/RawPtrRefCallArgsChecker.cpp`
- Purpose: framework plus three concrete checkers for unsafe raw pointer/reference arguments passed to calls and constructors: uncounted, unchecked, and unretained.
- Important symbols: abstract `RawPtrRefCallArgsChecker`, `visitCallOrConstructExpr`, `checkThisArg`, `checkArg`, `isPtrOriginSafe`, `shouldSkipCall`; concrete subclasses `UncountedCallArgsChecker`, `UncheckedCallArgsChecker`, `UnretainedCallArgsChecker`.
- Dependencies: `ASTUtils` pointer-origin tracing, `PtrTypesSemantics`, `RetainTypeChecker`, `TrivialFunctionAnalysis`, `EnsureFunctionAnalysis`, Cocoa conventions.
- Integration role: translation-unit AST traversal over calls, constructors, and ObjC messages. It validates actual arguments against parameter types and special-cases known-safe wrappers/transformations.
- Risks: skipping logic is extensive and heuristic, driven by function names, namespaces, triviality, and container methods; incorrect safelist entries directly change diagnostic behavior. Indirect calls rely on function prototype types when available.
- Study notes: `isPtrOriginSafe` delegates to `tryToFindPtrOrigin` with a callback that treats literals, safe-call-args, ensure-functions, and subclass-specific safe expressions/decls as acceptable origins.
