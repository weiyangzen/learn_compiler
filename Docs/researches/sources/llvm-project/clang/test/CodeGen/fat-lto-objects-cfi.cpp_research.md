# Research: sources/llvm-project/clang/test/CodeGen/fat-lto-objects-cfi.cpp

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/fat-lto-objects-cfi.cpp`
Purpose: verifies FatLTO embedded objects coexist with CFI passes and that cleaned IR no longer contains `llvm.type.test`/`llvm.type.checked.load` in final codegen. The split-file sources `a.cpp` and `b.cpp` probe indirect CFI via function pointers and virtual dispatch; risk is pass ordering between FatLTO cleanup and CFI lowering.
