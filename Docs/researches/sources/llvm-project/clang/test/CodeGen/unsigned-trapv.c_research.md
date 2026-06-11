# Research: sources/llvm-project/clang/test/CodeGen/unsigned-trapv.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/unsigned-trapv.c`
Purpose: tests interaction between `-ftrapv` and unsigned-overflow UBSan. `test_signed` should trap only signed overflow, while `test_unsigned` should still call UBSan handlers even when `-ftrapv` is also enabled; risk is one mode suppressing the other.
