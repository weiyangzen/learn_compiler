# Research: sources/llvm-project/clang/test/CIR/CodeGen/delete-array-unsized-dtor.cpp

Source group: `group-005057-d156c4a26775`
Grouped report: `Docs/researches/groups/group-005057-d156c4a26775_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/delete-array-unsized-dtor.cpp`
Verifies that unsized `operator delete[]` still uses an array cookie when element destruction is non-trivial, because element count is needed for the reverse destructor loop. The ABI-sensitive pieces are cookie address math (`-8`), reverse iteration, and calling `_ZdaPv` with only the allocation pointer.
