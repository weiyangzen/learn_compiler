# Research: sources/llvm-project/clang/test/CodeGen/windows-on-arm-stack-probe-size.c

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGen/windows-on-arm-stack-probe-size.c`
Attribute emission test for `"stack-probe-size"` on Windows ARM based on `-mstack-probe-size`. The function allocates a 4096-byte buffer to trigger relevant codegen context; integration role is target-function attribute selection, and the notable edge is that default/4096 should omit the explicit attribute.
