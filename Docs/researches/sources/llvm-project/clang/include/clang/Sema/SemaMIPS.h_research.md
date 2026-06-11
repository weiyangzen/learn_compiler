# Research: sources/llvm-project/clang/include/clang/Sema/SemaMIPS.h

Source group: `group-004811-acc9304ef27c`
Grouped report: `Docs/researches/groups/group-004811-acc9304ef27c_research.md`

## `sources/llvm-project/clang/include/clang/Sema/SemaMIPS.h`
- Purpose: MIPS target semantic checker for builtin calls, builtin CPU queries, argument validation, and interrupt attributes.
- Important symbols: `CheckMipsBuiltinFunctionCall`, `CheckMipsBuiltinCpu`, `CheckMipsBuiltinArgument`, `handleInterruptAttr`.
- Dependencies: `TargetInfo`, `CallExpr`, `ParsedAttr`, `SemaBase`.
- Integration/risk/study notes: the separate CPU-query checker suggests builtins expose target-feature introspection semantics in addition to instruction-like intrinsics.
