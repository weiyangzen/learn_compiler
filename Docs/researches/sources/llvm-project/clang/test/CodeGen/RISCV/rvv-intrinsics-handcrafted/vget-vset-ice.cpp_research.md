# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vget-vset-ice.cpp

Source group: `group-005708-0a4de85fed5f`
Grouped report: `Docs/researches/groups/group-005708-0a4de85fed5f_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vget-vset-ice.cpp`
Purpose: C++ regression test ensuring `constexpr` indices for `vget`/`vset` are constant-evaluated during IR emission, avoiding ICEs. Important symbols/config: `constexpr int foo() { return 1; }`; `__riscv_vget_v_i8m2_i8m1(src, foo())` lowers to `llvm.vector.extract` at byte offset `8`, and `vset` lowers to `llvm.vector.insert` at the same offset. Dependencies/integration: specifically exercises the C++ constant-evaluation path, not just C Sema. Risks/study notes: only one type pair is tested, but it targets a failure mode distinct from ordinary range checking.
