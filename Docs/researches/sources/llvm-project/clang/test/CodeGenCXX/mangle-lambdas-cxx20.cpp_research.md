# Research: sources/llvm-project/clang/test/CodeGenCXX/mangle-lambdas-cxx20.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-lambdas-cxx20.cpp`
- Purpose: C++20 analogue of the prior file, but with explicit template parameter lambdas and multiple defaulted parameters.
- Important symbols/config: `ft1<T>()` and variable template `vt1<T>`.
- Dependencies/integration: x86_64 macOS, `-std=c++20`.
- Risks/study notes: useful for comparing how default-argument lambdas are numbered/spelled once templated call operators exist.
