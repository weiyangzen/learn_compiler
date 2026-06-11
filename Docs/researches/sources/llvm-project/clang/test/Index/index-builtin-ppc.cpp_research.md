# Research: sources/llvm-project/clang/test/Index/index-builtin-ppc.cpp

Source group: `group-005830-76f4619c8f1c`
Grouped report: `Docs/researches/groups/group-005830-76f4619c8f1c_research.md`

## `sources/llvm-project/clang/test/Index/index-builtin-ppc.cpp`
Target-specific builtin-type USR test for PowerPC. It declares `testPpc(__vector_quad)` and `testIBM(__ibm128)` and runs under `--target=powerpc64 -target-cpu pwr10`. Integration role is stable builtin-type naming in index output; risk is fully target-feature gated.
