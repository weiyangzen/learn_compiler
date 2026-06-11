# Research: sources/llvm-project/clang/test/CodeGen/atomics-inlining.c

Source group: `group-005751-d81bd8b0a1a9`
Grouped report: `Docs/researches/groups/group-005751-d81bd8b0a1a9_research.md`

## `sources/llvm-project/clang/test/CodeGen/atomics-inlining.c`
Purpose: target-matrix test for when `__atomic_load/__atomic_store` are inlined for small types and when arrays still use libcalls. Important symbols are globals `c1/s1/i1/ll1/a1` etc. and `test1`; target coverage spans ARM, PPC32/64, MIPS32/64, SPARC v8/v9, and NVPTX. Integration role is target-dependent atomic inlineability and ABI of libcall size arguments; risk is regressing per-target thresholds or sign/zero extension of the size parameter.
