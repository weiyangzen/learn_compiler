# Research: sources/llvm-project/clang/test/SemaCXX/cxx2b-designated-initializers.cpp

Source group: `group-006070-e3f876172867`
Grouped report: `Docs/researches/groups/group-006070-e3f876172867_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx2b-designated-initializers.cpp`
- Purpose: tests C++23 designated initializers for anonymous/embedded aggregates and union override rules.
- Important symbols: `PR61118::S` anonymous-struct-in-union access via `.a`; `GH65143::Outer` with nested anonymous struct and `constexpr Outer x{.inner = {val}}`; `GH62156` union partial override diagnostics.
- Dependencies/configuration: `-std=c++23`, `-verify`.
- Integration role: exercises designated-initializer member lookup through anonymous aggregates and correct rejection of multiple active union-member initializations.
- Risks/study notes: union override diagnostics differ depending on trivial vs non-trivial active member destruction; anonymous aggregate path resolution is the main semantic target.
