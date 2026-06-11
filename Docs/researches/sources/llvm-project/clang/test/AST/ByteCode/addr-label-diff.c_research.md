# Research: sources/llvm-project/clang/test/AST/ByteCode/addr-label-diff.c

Source group: `group-005010-3feb20662402`
Grouped report: `Docs/researches/groups/group-005010-3feb20662402_research.md`

## `sources/llvm-project/clang/test/AST/ByteCode/addr-label-diff.c`
- Purpose: verifies folding of label-address differences into LLVM IR globals in C, under both old and new constant interpreters.
- Important symbols/config: `RUN` emits LLVM IR; `CHECK` inspects `ptrtoint(blockaddress(...))` and folded `sub`; test cases `f1`, `FoldableAddrLabelDiff`, `c`.
- Dependencies/integration: exercises constant-evaluation/codegen path for GNU label addresses.
- Risks/study notes: ABI/codegen relevant because it checks emitted global initializers, not just semantic acceptance.
