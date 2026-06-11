# Research: sources/llvm-project/clang/test/CodeGen/align-x68_64.c

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/align-x68_64.c`
Purpose: checks x86_64 target-dependent “large array” alignment behavior for globals and locals, especially Windows MSVC differences. Important symbols/config: global `arr[16]`, local `float x[4]`, and separate `CHECK` vs `MSVC` expectations (`align 16` vs `align 8/4`); integration is target ABI-dependent preferred alignment selection. Risks/study notes: this guards against accidentally applying SysV-style large-array alignment rules to MSVC.
