# Research: sources/llvm-project/clang/test/Index/index-designated-init-recovery.cpp

Source group: `group-005830-76f4619c8f1c`
Grouped report: `Docs/researches/groups/group-005830-76f4619c8f1c_research.md`

## `sources/llvm-project/clang/test/Index/index-designated-init-recovery.cpp`
Crash-resistance test for invalid designated initialization in recovery mode. `NoCrash` calls `t.method({.abc = 50});`, and the run expects the specific field-designator diagnostic while indexing under `-frecovery-ast`. Integration is “recover and continue” behavior, not semantic success.
