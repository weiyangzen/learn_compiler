# Research: sources/llvm-project/clang/lib/CodeGen/VarBypassDetector.cpp

Source group: `group-004897-d8f90294772f`
Grouped report: `Docs/researches/groups/group-004897-d8f90294772f_research.md`

## `sources/llvm-project/clang/lib/CodeGen/VarBypassDetector.cpp`
- Purpose: analyzes a function body to find local variable declarations whose scopes can be bypassed by `goto` or `switch` jumps.
- Important symbols: `Init()` resets state and builds scope data; `BuildScopeInformation()` walks declarations/statements, records origin scopes for jumps in `FromScopes`, destination scopes for labels/cases in `ToScopes`, and builds a parent-scope chain in `Scopes`; `Detect()` computes bypassed variables by walking scope ancestors from source and destination until they meet.
- Dependencies: `CodeGenModule`, AST `Stmt`/`Decl` classes, `runWithSufficientStackSpace()` to recurse safely.
- Integration role: lightweight alternative to `JumpScopeChecker`, used in CodeGen to know whether a local may be skipped by control flow and thus may need conservative treatment.
- Risks: `IndirectGotoStmt` immediately forces `AlwaysBypassed` because precise analysis is abandoned. The algorithm deliberately treats statement vs expression scope propagation differently, and mishandling that distinction would over/under-report bypasses.
- Study notes: the core idea is simple tree ancestry on synthetic scope nodes keyed only by local-storage `VarDecl`s. Labels/cases are handled iteratively to avoid deep recursion.
