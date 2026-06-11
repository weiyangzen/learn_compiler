# Research: sources/llvm-project/clang/test/Profile/branch-logical-mixed.cpp

Source group: `group-006030-054dac8a6db5`
Grouped report: `Docs/researches/groups/group-006030-054dac8a6db5_research.md`

## `sources/llvm-project/clang/test/Profile/branch-logical-mixed.cpp`
Purpose: checks branch-coverage instrumentation placement for mixed logical `&&`/`||` expressions, especially RHS true/false counters. Important symbol is `func()`; the `CHECK` indices against `@__profc__Z4funcv` verify exact counter-slot allocation for chained logicals and mixed nesting. Dependencies/integration: runs `clang_cc1` with `-fprofile-instrument=clang` and inspects emitted LLVM IR. Risk/study note: counter numbering is highly structural, so this is a sensitive regression detector for CFG lowering changes.
