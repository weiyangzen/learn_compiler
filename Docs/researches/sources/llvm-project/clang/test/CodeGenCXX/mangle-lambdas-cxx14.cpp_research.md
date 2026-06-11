# Research: sources/llvm-project/clang/test/CodeGenCXX/mangle-lambdas-cxx14.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-lambdas-cxx14.cpp`
- Purpose: checks mangling of lambdas appearing in default arguments within function templates, local structs, and variable templates in C++14.
- Important symbols/config: `ft1`, `ft2`, variable template `vt1`, plus `test_*` callers.
- Dependencies/integration: x86_64 macOS, `-std=c++14`.
- Risks/study notes: focuses on nested default-argument lambda naming and call emission.
