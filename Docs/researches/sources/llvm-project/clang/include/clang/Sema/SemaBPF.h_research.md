# Research: sources/llvm-project/clang/include/clang/Sema/SemaBPF.h

Source group: `group-004811-acc9304ef27c`
Grouped report: `Docs/researches/groups/group-004811-acc9304ef27c_research.md`

## `sources/llvm-project/clang/include/clang/Sema/SemaBPF.h`
- Purpose: BPF semantic support for builtin checking and preserve-access-index style metadata handling.
- Important symbols: `CheckBPFBuiltinFunctionCall`, `handlePreserveAIRecord`, `handlePreserveAccessIndexAttr`.
- Dependencies: `RecordDecl`, `CallExpr`, `Decl`, and parsed attributes via `SemaBase`.
- Integration/risk/study notes: the record-level hook suggests BPF semantics affect debug/CO-RE style type layout preservation, not just function calls; callers must route both declaration and builtin paths through this helper.
