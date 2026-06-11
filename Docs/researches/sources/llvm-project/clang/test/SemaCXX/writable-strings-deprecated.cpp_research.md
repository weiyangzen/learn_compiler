# Research: sources/llvm-project/clang/test/SemaCXX/writable-strings-deprecated.cpp

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaCXX/writable-strings-deprecated.cpp`
Mode-sensitive test for converting string literals to `char *`, with warnings vs errors depending on standard and flags like `-fwritable-strings` or `-Werror=deprecated`. It also keeps the deprecated `++bool` warning alive for pre-C++17 modes. Integration role is standards/flag severity control.
