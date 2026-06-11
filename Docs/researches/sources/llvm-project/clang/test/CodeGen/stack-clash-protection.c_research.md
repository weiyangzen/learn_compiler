# Research: sources/llvm-project/clang/test/CodeGen/stack-clash-protection.c

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/stack-clash-protection.c`
Purpose: verifies that stack-clash protection emits function attrs and module flags for large fixed frames, VLAs, and `__builtin_alloca`. `large_stack`, `vla`, and `builtin_alloca` should all share `"probe-stack"="inline-asm"` and `"stack-probe-size"="8192"`. Risk is incomplete coverage for dynamic stack growth cases.
