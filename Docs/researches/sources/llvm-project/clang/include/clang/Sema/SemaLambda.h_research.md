# Research: sources/llvm-project/clang/include/clang/Sema/SemaLambda.h

Source group: `group-004811-acc9304ef27c`
Grouped report: `Docs/researches/groups/group-004811-acc9304ef27c_research.md`

## `sources/llvm-project/clang/include/clang/Sema/SemaLambda.h`
- Purpose: lambda-specific semantic helper declarations.
- Important symbols: `getStackIndexOfNearestEnclosingCaptureCapableLambda`.
- Dependencies: `ASTLambda.h`, `ArrayRef`, `UnsignedOrNone`, forward-declared `FunctionScopeInfo`, `ValueDecl`, and `Sema`.
- Integration/risk/study notes: the helper operates on Sema’s function-scope stack and capture rules; correctness depends on precise interpretation of “capture-capable” across nested lambdas.
