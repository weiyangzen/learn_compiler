# Research: sources/llvm-project/clang/test/CodeGen/distributed-thin-lto/memprof-pgho.cpp

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/distributed-thin-lto/memprof-pgho.cpp`
Purpose: end-to-end distributed ThinLTO test ensuring PGHO/memprof hot-cold allocation optimization coexists with alloc-token instrumentation. Symbols are `foo`, `main`, `memprof.yaml`, and special replacement call targets like `_Znam12__hot_cold_t`; risk is pass pipeline interference changing allocation call shapes.
