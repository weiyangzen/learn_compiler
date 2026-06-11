# Research: sources/llvm-project/clang/test/CodeGen/mips-unsupported-nan.c

Source group: `group-005770-f56b703faac1`
Grouped report: `Docs/researches/groups/group-005770-f56b703faac1_research.md`

## `sources/llvm-project/clang/test/CodeGen/mips-unsupported-nan.c`
Purpose: tests architecture-dependent acceptance of `-mnan=2008` vs `-mnan=legacy` and the resulting IR constants. Key symbols/config: many `-march` cases, warning text, globals initialized with `__builtin_nan("")`, and checks for legacy `snan`/`nan(payload)` vs `qnan`; integration role is frontend option validation plus APFloat constant-generation coverage; risk/study note is quiet-bit conventions differ between legacy and 2008 NaN modes.
