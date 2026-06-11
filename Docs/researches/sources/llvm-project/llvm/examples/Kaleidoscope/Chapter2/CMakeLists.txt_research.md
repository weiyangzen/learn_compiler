# Research: sources/llvm-project/llvm/examples/Kaleidoscope/Chapter2/CMakeLists.txt

Source group: `group-006144-14c274a340a4`
Grouped report: `Docs/researches/groups/group-006144-14c274a340a4_research.md`

## `sources/llvm-project/llvm/examples/Kaleidoscope/Chapter2/CMakeLists.txt`
Build recipe for the non-BuildingAJIT Chapter 2 parser-only example. It adds `Kaleidoscope-Ch2` from `toy.cpp`, suppresses GCC-compatible `-Wno-unused-private-field`, and on MSVC links `-ignore:4199` to silence a specific delayed-load warning. Integration role: small portability wrapper around a single-source tutorial binary. Study note: the warning suppression matches the intentionally skeletal AST classes that store fields not yet consumed.
