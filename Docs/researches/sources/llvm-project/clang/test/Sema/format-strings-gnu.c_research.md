# Research: sources/llvm-project/clang/test/Sema/format-strings-gnu.c

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/format-strings-gnu.c`
GNU-format extension test for `%L` with integer conversions, `%Z`, and Linux/FreeBSD acceptance of `%Ld/%Lu/%Lx`. `test`, `testAlwaysInvalid`, and the `printf_longlong/scanf_longlong` helpers split allowed vs always-invalid cases. Integration role is GNU dialect parsing plus suggestion quality (`ll` notes).
