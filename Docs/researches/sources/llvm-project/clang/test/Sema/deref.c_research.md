# Research: sources/llvm-project/clang/test/Sema/deref.c

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/deref.c`
C90 pedantic test for dereference/address-of behavior on incomplete, array-pointer, and `void *` types. `foo`-`foo6` verify that `&*x` is acceptable for normal pointers, warns for `void *`, and that `const void` objects can still have their address taken. Integration role is operand/type checking around indirection and lvalue formation; risk is mostly extension-warning wording.
