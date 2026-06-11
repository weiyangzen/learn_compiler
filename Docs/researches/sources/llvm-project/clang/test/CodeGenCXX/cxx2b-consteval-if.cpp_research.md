# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx2b-consteval-if.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx2b-consteval-if.cpp`
Purpose: verifies `if consteval` / `if !consteval` branch pruning in emitted IR. Important symbols are `f`, `g`, and `GH55638::is_constant_evaluated/test`; checks ensure only runtime branches survive and constant-evaluated branches do not emit calls. Integration role: immediate-branch selection coverage similar to `if constexpr`, but specifically for C++23 consteval-if semantics.
