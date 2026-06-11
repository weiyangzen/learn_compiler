# Research: sources/llvm-project/clang/test/CodeGen/sret.c

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/sret.c`
Purpose: checks ABI lowering for large struct returns via hidden sret pointers. `foo1`/`foo2` declarations, `foo3` definition, and `bar` callsites must use `sret(%struct.abc)`; AMDGCN additionally expects the sret pointer in alloca addrspace(5). Risk is target-specific sret address-space or attribute mismatches.
