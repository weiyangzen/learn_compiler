# Research: sources/llvm-project/clang/test/CodeGen/ubsan-asan-noreturn.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/ubsan-asan-noreturn.c`
Purpose: verifies coexistence of ASan no-return handling and UBSan unreachable after a declared `noreturn` call. `calls_noreturn` and `my_longjmp` are the key symbols; the risk is attribute handling or CFG cleanup removing one sanitizer hook.
