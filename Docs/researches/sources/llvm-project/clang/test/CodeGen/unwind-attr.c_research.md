# Research: sources/llvm-project/clang/test/CodeGen/unwind-attr.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/unwind-attr.c`
Purpose: validates frontend inference of `nounwind`/unwind-related attributes with and without `-fexceptions`, and special handling for weak functions. Symbols `test0`-`test2` and `opaque` show when Clang can infer `nounwind`; risk is over-inference under exception-enabled builds.
