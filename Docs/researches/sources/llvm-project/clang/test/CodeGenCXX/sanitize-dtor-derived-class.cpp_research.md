# Research: sources/llvm-project/clang/test/CodeGenCXX/sanitize-dtor-derived-class.cpp

Source group: `group-005794-ac6c95118eb8`
Grouped report: `Docs/researches/groups/group-005794-ac6c95118eb8_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/sanitize-dtor-derived-class.cpp`
Checks poisoning order for classes with virtual destructors: member fields are poisoned in `D2`, bases are destroyed, then the vptr is poisoned in the complete object path. It is useful for understanding the split among `D0`/`D1`/`D2` and where MSan hooks belong.
