# Research: sources/llvm-project/clang/test/CodeGenCXX/mangle-cxx2c.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-cxx2c.cpp`
- Purpose: tests C++2c pack indexing mangling in value and type packs.
- Important symbols/config: namespace `GH112003`, templates `foo`, `bar`, alias `First`, function `baz`, and `fn()` instantiations.
- Dependencies/integration: Itanium ABI, `-std=c++2c`.
- Risks/study notes: forward-looking ABI coverage; includes a FIXME around partially substituted packs.
