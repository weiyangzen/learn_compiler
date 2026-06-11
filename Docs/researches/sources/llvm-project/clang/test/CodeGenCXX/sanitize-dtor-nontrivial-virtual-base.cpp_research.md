# Research: sources/llvm-project/clang/test/CodeGenCXX/sanitize-dtor-nontrivial-virtual-base.cpp

Source group: `group-005794-ac6c95118eb8`
Grouped report: `Docs/researches/groups/group-005794-ac6c95118eb8_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/sanitize-dtor-nontrivial-virtual-base.cpp`
More complex MSan ordering test with a non-trivial member, non-trivial base, and virtual base. It demonstrates how field poisoning is split around member destructor calls and how vptr poisoning of the virtual base happens after its own fields are handled.
