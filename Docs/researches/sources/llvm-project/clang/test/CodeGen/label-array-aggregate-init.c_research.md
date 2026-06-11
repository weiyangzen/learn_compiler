# Research: sources/llvm-project/clang/test/CodeGen/label-array-aggregate-init.c

Source group: `group-005768-7765d6e6a3cd`
Grouped report: `Docs/researches/groups/group-005768-7765d6e6a3cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/label-array-aggregate-init.c`
Purpose: verifies blockaddress constants can appear inside aggregate compound literals. `main` forms `(void *[]){ &&L, 0, 0 }` and passes it to `receivePtrs`; the global constant `@constinit` should contain `blockaddress(@main, %L)`. Dependency is MSVC x86_64 triple plus labels-as-values extension. Integration role: tests constant lowering for label addresses in aggregate initializers. Risk: blockaddress constants are backend-sensitive and easy to mishandle in constant folding.
