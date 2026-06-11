# Research: sources/llvm-project/clang/test/CodeGenCXX/mangle-cxx2a.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-cxx2a.cpp`
- Purpose: checks C++20 three-way-comparison expression mangling inside a dependent `decltype`.
- Important symbols/config: namespace `spaceship`, `operator<=>(X,Y)`, template `f(decltype(Y() < X(), T()))`.
- Dependencies/integration: x86_64 Linux, `-std=c++2a`.
- Risks/study notes: narrow ABI test for a new expression form.
