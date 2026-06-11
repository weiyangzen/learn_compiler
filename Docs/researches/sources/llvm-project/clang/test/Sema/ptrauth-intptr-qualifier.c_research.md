# Research: sources/llvm-project/clang/test/Sema/ptrauth-intptr-qualifier.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/ptrauth-intptr-qualifier.c`
Validates that `__ptrauth` qualifiers only apply to pointers or pointer-sized integers. It rejects small and oversized integer types, allows `unsigned long long`/`size_t`-like cases, and forbids ptrauth-qualified parameter/return types. This is core qualifier-placement checking.
