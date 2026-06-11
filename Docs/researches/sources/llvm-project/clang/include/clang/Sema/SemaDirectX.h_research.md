# Research: sources/llvm-project/clang/include/clang/Sema/SemaDirectX.h

Source group: `group-004811-acc9304ef27c`
Grouped report: `Docs/researches/groups/group-004811-acc9304ef27c_research.md`

## `sources/llvm-project/clang/include/clang/Sema/SemaDirectX.h`
- Purpose: DirectX-specific semantic checking hook for builtin functions.
- Important symbols: `CheckDirectXBuiltinFunctionCall`.
- Dependencies: `CallExpr` and `SemaBase`.
- Integration/risk/study notes: very narrow surface; likely paired with HLSL/DirectX target support elsewhere, but only builtin-call validation is exposed here.
