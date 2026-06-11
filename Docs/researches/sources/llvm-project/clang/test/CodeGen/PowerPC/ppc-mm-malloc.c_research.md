# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-mm-malloc.c

Source group: `group-005174-7b5d3f01ecf3`
Grouped report: `Docs/researches/groups/group-005174-7b5d3f01ecf3_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-mm-malloc.c`
This is the big-endian/Linux+AIX companion to the LE `_mm_malloc` test. It checks the same helper structure and behavior from `<mm_malloc.h>`, including alignment normalization, `posix_memalign`, and `_mm_free` lowering to `free`. The risk profile matches the LE file: native-header dependence and fragility to header implementation refactors.
