# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-vls-compare-ops.c

Source group: `group-005711-8f3bb97e96e2`
Grouped report: `Docs/researches/groups/group-005711-8f3bb97e96e2_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-vls-compare-ops.c`
This file checks how fixed-length RVV comparisons lower for integer, unsigned, and floating vectors, covering `==`, `!=`, `<`, `<=`, `>`, and `>=` with the same fixed-VLEN typedef scheme. The notable behavior is that comparisons return integer vectors, not RVV mask types: IR emits `icmp`/`fcmp` followed by `sext` to all-zeros/all-ones lanes; study notes are the ordered float predicates (`oeq/olt/ole/ogt/oge`) versus unordered-not-equal (`une`), and the main risk is that users could misread these results as boolean vectors rather than lane-wise mask materialization.
