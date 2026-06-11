# Research: sources/llvm-project/clang/include/clang/Sema/SemaHexagon.h

Source group: `group-004811-acc9304ef27c`
Grouped report: `Docs/researches/groups/group-004811-acc9304ef27c_research.md`

## `sources/llvm-project/clang/include/clang/Sema/SemaHexagon.h`
- Purpose: Hexagon target-specific builtin semantic checker.
- Important symbols: `CheckHexagonBuiltinFunctionCall` and `CheckHexagonBuiltinArgument`.
- Dependencies: `CallExpr` and `SemaBase`.
- Integration/risk/study notes: split between whole-call and argument-only validation, indicating some diagnostics are reused or staged.
