# Research: sources/llvm-project/clang/test/CodeGen/mips64-f128-literal.c

Source group: `group-005770-f56b703faac1`
Grouped report: `Docs/researches/groups/group-005770-f56b703faac1_research.md`

## `sources/llvm-project/clang/test/CodeGen/mips64-f128-literal.c`
Purpose: confirms that long-double literals on MIPS64 N64 lower as `fp128`. Key symbols/config: typedef `LD`, function `foo0`, and `ret fp128`; integration role is target long-double representation coverage; study note is this is a narrow literal/type-model sanity check.
