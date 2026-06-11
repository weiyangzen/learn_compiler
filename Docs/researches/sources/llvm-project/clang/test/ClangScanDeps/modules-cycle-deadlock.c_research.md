# Research: sources/llvm-project/clang/test/ClangScanDeps/modules-cycle-deadlock.c

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/modules-cycle-deadlock.c`
Concurrency deadlock regression for cyclic implicit modules. `m.h` includes `n.h` and vice versa with debug sleeps; parallel scan-deps must fail with explicit cyclic-dependency diagnostics rather than hanging on module locks.
