# Research: sources/llvm-project/clang/test/Sema/c2x-func-prototype.c

Source group: `group-006051-906907c1e9a5`
Grouped report: `Docs/researches/groups/group-006051-906907c1e9a5_research.md`

## `sources/llvm-project/clang/test/Sema/c2x-func-prototype.c`
Purpose: capture the C23 change where `void f();` is a zero-parameter prototype rather than old-style unspecified arguments. `call` verifies too-many-argument errors and function-pointer compatibility, and `redecl1`/`redecl2` ensure declarations with and without explicit parameters no longer merge in C23. Dependencies/config: compared across C2x and older modes. Study note: this file is important for understanding how C23 tightens both calls and redeclaration merging.
