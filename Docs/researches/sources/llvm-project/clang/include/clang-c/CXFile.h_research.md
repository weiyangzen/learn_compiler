# Research: sources/llvm-project/clang/include/clang-c/CXFile.h

Source group: `group-004760-7a0e00415517`
Grouped report: `Docs/researches/groups/group-004760-7a0e00415517_research.md`

## `sources/llvm-project/clang/include/clang-c/CXFile.h`
C API for source-file handles: filename lookup, mtime, stable unique IDs, equality, and real-path probing. Important ABI types are opaque `CXFile` and POD `CXFileUniqueID`. Integration role is foundational for source-location and translation-unit APIs; ownership of returned names follows `CXString` conventions rather than raw pointers.
