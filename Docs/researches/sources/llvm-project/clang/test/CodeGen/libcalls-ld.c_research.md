# Research: sources/llvm-project/clang/test/CodeGen/libcalls-ld.c

Source group: `group-005768-7765d6e6a3cd`
Grouped report: `Docs/researches/groups/group-005768-7765d6e6a3cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/libcalls-ld.c`
Purpose: XFAIL sibling of `libcalls-d.c` for `long double exp2l`. `t4` exists to specify desired behavior around math errno and optimization. Dependencies are long-double support and libcall simplification. Integration role: future-facing expected behavior documentation. Risk: same as above; currently non-passing by design.
