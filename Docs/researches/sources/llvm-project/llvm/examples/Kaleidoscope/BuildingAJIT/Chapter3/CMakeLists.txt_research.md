# Research: sources/llvm-project/llvm/examples/Kaleidoscope/BuildingAJIT/Chapter3/CMakeLists.txt

Source group: `group-006144-14c274a340a4`
Grouped report: `Docs/researches/groups/group-006144-14c274a340a4_research.md`

## `sources/llvm-project/llvm/examples/Kaleidoscope/BuildingAJIT/Chapter3/CMakeLists.txt`
Build recipe for `BuildingAJIT-Ch3`. Compared with Chapter2 it adds `TransformUtils`, which aligns with more advanced ORC/lazy compilation plumbing in this chapter. `add_kaleidoscope_chapter(BuildingAJIT-Ch3 toy.cpp)` keeps the executable registered under the shared examples umbrella. Study note: the link set signals a transition from eager IR submission toward compile-on-demand support.
