# Research: sources/llvm-project/clang/test/CodeGen/mips-unsigned-extend.c

Source group: `group-005770-f56b703faac1`
Grouped report: `Docs/researches/groups/group-005770-f56b703faac1_research.md`

## `sources/llvm-project/clang/test/CodeGen/mips-unsigned-extend.c`
Purpose: similar to the previous file, but for a fixed-parameter unsigned argument. Key symbols/config: `foo(unsigned)` and caller `foo1`, with checks for `i32 noundef signext`; integration role is ABI argument-attribute coverage; study note is this documents that MIPS ABI extension attributes in IR are not a simple mirror of C signedness.
