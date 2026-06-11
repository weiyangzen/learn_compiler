# Research: sources/llvm-project/clang/test/Sema/format-strings-bitfield-promotion.cxx

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/format-strings-bitfield-promotion.cxx`
C++ counterpart to the previous file, asserting no warnings because C++ does not apply the same long-to-int bit-field promotion here. Same `struct bitfields` and `printf` calls, opposite expectation. Integration role is language-mode split at variadic promotion checking.
