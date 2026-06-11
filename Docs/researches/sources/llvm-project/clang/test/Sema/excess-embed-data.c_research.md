# Research: sources/llvm-project/clang/test/Sema/excess-embed-data.c

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/excess-embed-data.c`
C23/C++ test for `#embed` producing too many initializer elements. Arrays `a`-`e` and structs `S`/`S1` cover array, string, struct, and nested-struct excess data, with C warning vs C++ error splits. Integration role is initializer counting when the source payload comes from embedded bytes.
