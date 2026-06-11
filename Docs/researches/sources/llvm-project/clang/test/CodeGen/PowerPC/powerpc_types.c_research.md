# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/powerpc_types.c

Source group: `group-005174-7b5d3f01ecf3`
Grouped report: `Docs/researches/groups/group-005174-7b5d3f01ecf3_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/powerpc_types.c`
This is a very small ABI-layout sanity test for PPC BSD SVR4-like targets. The globals `va_list_size`, `long_double_size`, and `double_size` force `sizeof` values into IR, checking `va_list` as 12 bytes and both floating types as 8 bytes. Its integration role is catching target-data-layout regressions cheaply.
