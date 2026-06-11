# Research: sources/llvm-project/clang/test/Analysis/malloc-checker-arg-uaf.c

Source group: `group-005042-8bcd702b37d3`
Grouped report: `Docs/researches/groups/group-005042-8bcd702b37d3_research.md`

## `sources/llvm-project/clang/test/Analysis/malloc-checker-arg-uaf.c`
- Purpose: focused checker test for reporting use-after-free when freed pointers or derived field addresses are passed as arguments to unknown functions.
- Key configuration: `core,unix.Malloc`.
- Important symbols: `use(void *)`, `struct Obj`, `test_direct_param_uaf`, `test_struct_field_uaf`, `test_nested_field`.
- Dependencies: malloc/free declarations from the simulator header.
- Integration role: validates argument checking, not just direct dereferences, and avoids false positives on constants or stack addresses.
- Risks/study notes: distinguishes safe nested alloc use before free from unsafe reuse after free.
