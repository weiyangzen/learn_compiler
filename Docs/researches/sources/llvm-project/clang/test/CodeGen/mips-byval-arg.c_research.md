# Research: sources/llvm-project/clang/test/CodeGen/mips-byval-arg.c

Source group: `group-005770-f56b703faac1`
Grouped report: `Docs/researches/groups/group-005770-f56b703faac1_research.md`

## `sources/llvm-project/clang/test/CodeGen/mips-byval-arg.c`
Purpose: checks MIPS ABI coercion for passing a small aggregate by value. Key symbols/config: `S0` with `float[3]`, caller `foo1`, callee decl `foo2`, and O32 vs N64 coerce signatures; integration role is ABI argument-lowering coverage; study note is the aggregate is exploded into register-sized pieces rather than passed as a literal struct parameter.
