# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-zvector3.c

Source group: `group-005719-a6720cbf085b`
Grouped report: `Docs/researches/groups/group-005719-a6720cbf085b_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-zvector3.c`
- Purpose: z15 positive codegen suite for newer vector builtins beyond the z14 set, especially byte-reverse loads/stores, string-search, and conversion builtins.
- Important symbols: `test_core`, `test_integer`, `test_string`, `test_float`; extensive globals exercise many overloads, including `__int128` vectors and condition-code out-parameter `cc`.
- Configuration: `-target-cpu z15`, optimized IR and asm checked separately.
- Dependencies: `<vecintrin.h>`; SystemZ intrinsics like `vsld`, `vsrd`, `vstrs*`; backend combines patterns into endian-aware instructions such as `vlbrh`, `vlebrf`, `vsterg`.
- Integration role: proves Clang header builtins and SelectionDAG/isel patterns expose z15 instructions and fused idioms correctly.
- Risks: many checks depend on pattern combining rather than only direct builtin lowering, so optimizer/isel reshaping can cause churn.
- Study notes: `test_core` is especially valuable for understanding byte/element reverse fusion opportunities in the backend.
