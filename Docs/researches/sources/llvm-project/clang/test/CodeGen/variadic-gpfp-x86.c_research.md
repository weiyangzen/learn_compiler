# Research: sources/llvm-project/clang/test/CodeGen/variadic-gpfp-x86.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/variadic-gpfp-x86.c`
Purpose: checks x86_64 SysV `va_arg` classification for a mixed FP/integer aggregate. `struct Bar` and `foo(__builtin_va_list)` validate use of the FP offset and overflow area logic; risk is fetching the struct from the wrong register save area.
