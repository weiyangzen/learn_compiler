# Research: sources/llvm-project/clang/include/clang/Sema/SemaNVPTX.h

Source group: `group-004811-acc9304ef27c`
Grouped report: `Docs/researches/groups/group-004811-acc9304ef27c_research.md`

## `sources/llvm-project/clang/include/clang/Sema/SemaNVPTX.h`
- Purpose: NVPTX target-specific builtin semantic checker.
- Important symbols: `CheckNVPTXBuiltinFunctionCall`.
- Dependencies: `TargetInfo`, `CallExpr`, `SemaBase`.
- Integration/risk/study notes: NVPTX is handled separately from broader CUDA semantics; this split likely keeps target builtin argument rules distinct from host/device call legality.
