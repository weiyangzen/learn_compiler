# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx20-p0388-unbound-ary.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx20-p0388-unbound-ary.cpp`
Purpose: tests C++20 conversions/bindings to unbounded arrays, including lambdas and constexpr rvalue array references. Important symbols are namespace `One`, `frob1/frob2/foo`, and `gh151716`; checks ensure array references decay/bind without extra wrapper code and that constexpr evaluation of temporary arrays reduces to constants. Risk: array type canonicalization and lifetime treatment are the main subtleties.
