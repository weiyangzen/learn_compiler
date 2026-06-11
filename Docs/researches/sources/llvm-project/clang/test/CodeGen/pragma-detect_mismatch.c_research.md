# Research: sources/llvm-project/clang/test/CodeGen/pragma-detect_mismatch.c

Source group: `group-005773-2c105d421b7d`
Grouped report: `Docs/researches/groups/group-005773-2c105d421b7d_research.md`

## `sources/llvm-project/clang/test/CodeGen/pragma-detect_mismatch.c`
Purpose: validates MSVC-style `#pragma detect_mismatch` emission into `llvm.linker.options` and suppression on non-Windows AMDGCN. Important inputs are pragma strings `"test"`/`"test2"` and macro `BAR`; dependency is `-fms-extensions`. Integration role: metadata plumbing test from pragmas to linker options; risk is low and target-policy based.
