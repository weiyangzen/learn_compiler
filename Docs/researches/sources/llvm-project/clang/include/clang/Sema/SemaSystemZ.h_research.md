# Research: sources/llvm-project/clang/include/clang/Sema/SemaSystemZ.h

Source group: `group-004812-6b312b24d08c`
Grouped report: `Docs/researches/groups/group-004812-6b312b24d08c_research.md`

## `sources/llvm-project/clang/include/clang/Sema/SemaSystemZ.h`
Minimal SystemZ target hook exposing `CheckSystemZBuiltinFunctionCall`. It depends only on `CallExpr` and `SemaBase`, so it is a narrow target-specific validator inserted into generic builtin-call semantic checking. Integration is simple, but the lack of additional helpers indicates most policy is hidden in implementation or shared utilities. Study note: use this as an index point for SystemZ builtin semantics, not as a source of target ABI structure.
