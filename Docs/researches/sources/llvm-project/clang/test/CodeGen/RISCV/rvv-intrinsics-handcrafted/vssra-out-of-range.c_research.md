# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vssra-out-of-range.c

Source group: `group-005709-9e421df9500a`
Grouped report: `Docs/researches/groups/group-005709-9e421df9500a_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vssra-out-of-range.c`
- Purpose: Visible code checks out-of-range immediate handling for `__riscv_vssrl_*` builtins, despite the filename saying `vssra`.
- Symbols/config: `-verify` under vector/fp features; tests `u32m1` base, masked, and policy-suffixed forms, all expecting rejection of immediate `5` outside `[0, 3]`.
- Integration/risk/study: The filename/code mismatch is the main risk here, and the file appears duplicated by `vssrl-out-of-range.c` in this subset. That makes it a maintenance hazard and suggests true `vssra` negative coverage may be absent here.
