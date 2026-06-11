# Research: sources/llvm-project/clang/test/SemaCXX/uninitialized-no-ctor.cpp

Source group: `group-006080-1283b40a7db3`
Grouped report: `Docs/researches/groups/group-006080-1283b40a7db3_research.md`

## `sources/llvm-project/clang/test/SemaCXX/uninitialized-no-ctor.cpp`
- Purpose: warns when a class template instantiation has a reference member but no constructor to initialize it.
- Important symbols/config: `RefMem<T>` with member `T &M`, instantiated as `RefMem<int &>` via `RefRef`.
- Dependencies/integration: class completeness / synthesized constructor diagnostics, not CFG analysis.
- Risks/study notes: this guards the structural “will never be initialized” warning path rather than use-site analysis.
