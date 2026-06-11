# Research: sources/llvm-project/clang/test/CodeGen/annotations-builtin.c

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/annotations-builtin.c`
Purpose: checks `__builtin_annotation` lowering across scalar widths and pointer-int-pointer roundtrips, while ensuring unreachable code after `return` does not emit annotation calls. Important symbols/config: `foo`, globals `llfoo/intfoo/shortfoo/charfoo`, calls to `llvm.annotation.i{8,16,32,64}`, and pointer casts around annotated pointers; integration is builtin-to-intrinsic lowering and dead-code handling. Risks/study notes: pointer annotations rely on integer casts here, so target integer width assumptions are implicit.
