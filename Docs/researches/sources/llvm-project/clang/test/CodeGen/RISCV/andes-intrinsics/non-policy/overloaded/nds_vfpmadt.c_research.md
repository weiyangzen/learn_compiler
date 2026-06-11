# Research: sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/non-policy/overloaded/nds_vfpmadt.c

Source group: `group-005176-c918c49016d9`
Grouped report: `Docs/researches/groups/group-005176-c918c49016d9_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/non-policy/overloaded/nds_vfpmadt.c`
Purpose: same overloaded-API coverage as `vfpmadb`, but for `__riscv_nds_vfpmadt`. Important symbols/config: `+xandesvpackfph`, CHECKs for `@llvm.riscv.nds.vfpmadt` / `.mask`, RM encoding `7` vs `0`, and masked policy immediate `3`. Dependencies/integration: isolates overloaded builtin routing for the `vfpmadt` opcode family. Risks/study notes: the file is a near-isomorphic twin of `vfpmadb`; that makes it good for catching name mismatches while offering little independent semantic coverage.
