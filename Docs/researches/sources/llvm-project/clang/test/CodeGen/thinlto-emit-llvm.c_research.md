# Research: sources/llvm-project/clang/test/CodeGen/thinlto-emit-llvm.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/thinlto-emit-llvm.c`
Purpose: proves the ThinLTO backend path supports `-emit-llvm` and `-emit-llvm-bc`, not just object emission. `foo` is the only symbol; the test integrates `%clang_cc1` with a generated ThinLTO index, and the risk is backend code paths being object-only.
