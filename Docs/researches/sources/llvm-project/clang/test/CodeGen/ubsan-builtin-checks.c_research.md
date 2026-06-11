# Research: sources/llvm-project/clang/test/CodeGen/ubsan-builtin-checks.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/ubsan-builtin-checks.c`
Purpose: checks UBSan instrumentation for invalid builtin inputs to `ctz`, `clz`, and `assume`. Symbols `check_ctz`, `check_clz`, and `check_assume` also split targets that want poison vs non-poison intrinsics; the integration risk is frontend omission of runtime checks even when LLVM intrinsics encode behavior.
