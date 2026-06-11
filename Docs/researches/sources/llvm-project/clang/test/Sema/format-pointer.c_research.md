# Research: sources/llvm-project/clang/test/Sema/format-pointer.c

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/format-pointer.c`
Pointer-format compatibility test across C/C++/ObjC and pedantic modes. `f` checks `%p` with `void *`, typed pointers, arrays, `nullptr_t`, Objective-C `id`, and blocks, both for `printf` and `scanf`. Integration role is defining how permissive `%p` should be versus pedantic exact-`void*` diagnostics.
