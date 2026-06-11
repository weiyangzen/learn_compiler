# Research: sources/llvm-project/clang/test/CodeGenCXX/x86_64-vaarg.cpp

Source group: `group-005797-331e8e652085`
Grouped report: `Docs/researches/groups/group-005797-331e8e652085_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/x86_64-vaarg.cpp`
Purpose: verify SysV x86_64 `__builtin_va_arg` lowering for aggregates with empty subobjects combined with FP or GP payloads, including correct `gp_offset`/`fp_offset` vs overflow-area behavior. Important symbols are `empty`, `s1`-`s6`, and the detailed checked control flow around `__va_list_tag`. Dependencies are SysV varargs ABI and LLVM IR expansion of `va_arg`. Study note: this file is primarily about classifying hidden-empty-plus-real-data structs into GP/FP register lanes or stack overflow area.
