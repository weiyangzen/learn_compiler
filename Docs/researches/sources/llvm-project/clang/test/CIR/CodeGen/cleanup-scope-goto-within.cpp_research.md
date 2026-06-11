# Research: sources/llvm-project/clang/test/CIR/CodeGen/cleanup-scope-goto-within.cpp

Source group: `group-005055-acdb83715a52`
Grouped report: `Docs/researches/groups/group-005055-acdb83715a52_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/cleanup-scope-goto-within.cpp`
Purpose: tests `goto` that stays within the same cleanup lifetime, including a jump into a nested conditional region without leaving the owning cleanup scope. Important symbols are `test_goto_within_cleanup` and `test_goto_jump_into_nested_op`; the checks emphasize that `a` is destroyed once at the cleanup epilogue and that intra-scope labels lower to plain branches rather than cleanup-state switches. Dependencies/integration: same CIR/LLVM/OGCG comparison pipeline as the previous file, but focused on label placement inside `cir.cleanup.scope`. Risks/study notes: this guards against over-eager cleanup insertion on intra-scope jumps and against malformed CFG when labels appear inside nested ops.
