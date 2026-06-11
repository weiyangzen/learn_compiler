# Research: sources/llvm-project/clang/test/CodeGen/lanai-regparm.c

Source group: `group-005768-7765d6e6a3cd`
Grouped report: `Docs/researches/groups/group-005768-7765d6e6a3cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/lanai-regparm.c`
Purpose: checks Lanai `-mregparm 4` and per-function `regparm(0)` attribute override. `f0` calls `f1` with first four ints `inreg`, while `f2` receives normal arguments due to explicit override. Dependency is Lanai target and regparm option handling. Integration role: option/attribute interaction for calling convention lowering. Risk is ABI breakage if override precedence changes.
