# Research: sources/llvm-project/clang/include/clang/Sema/SemaLoongArch.h

Source group: `group-004811-acc9304ef27c`
Grouped report: `Docs/researches/groups/group-004811-acc9304ef27c_research.md`

## `sources/llvm-project/clang/include/clang/Sema/SemaLoongArch.h`
- Purpose: LoongArch target semantic checker for builtin calls.
- Important symbols: `CheckLoongArchBuiltinFunctionCall`.
- Dependencies: `TargetInfo`, `CallExpr`, `SemaBase`.
- Integration/risk/study notes: target info is explicit here, so builtin validation likely depends on CPU/feature configuration rather than just builtin ID shape.
