# Research: sources/llvm-project/clang/test/CodeGen/cfi-icall-cross-dso2.c

Source group: `group-005763-cf200b8f8668`
Grouped report: `Docs/researches/groups/group-005763-cf200b8f8668_research.md`

## `sources/llvm-project/clang/test/CodeGen/cfi-icall-cross-dso2.c`
- Purpose: regression test ensuring cross-DSO `cfi-icall` handles non-`FunctionDecl` definitions without crashing.
- Important symbols/configuration: function `f`, global `pf = f`, and a block literal global `g`.
- Dependencies/integration: checks that `f` still gets `!type` metadata and that the block literal path does not break metadata emission.
- Risks/study notes: very small test; the block literal is the edge case.
