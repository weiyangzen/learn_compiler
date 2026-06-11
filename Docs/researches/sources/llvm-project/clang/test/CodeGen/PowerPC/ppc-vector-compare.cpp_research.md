# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-vector-compare.cpp

Source group: `group-005174-7b5d3f01ecf3`
Grouped report: `Docs/researches/groups/group-005174-7b5d3f01ecf3_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-vector-compare.cpp`
This C++ codegen test checks that `operator==` on Altivec/VSX vector types returns a scalar `bool` via PPC predicate intrinsics. `test1` covers `vector unsigned short`, while `test2` covers `vector unsigned long`, `vector long`, `vector unsigned long long`, `vector long long`, and `vector double`, expecting `vcmpequh.p`, `vcmpequd.p`, and `xvcmpeqdp.p`. Its integration role is frontend operator lowering for vector comparisons, with the main risk being confusion between vector-mask and scalar-predicate semantics.
