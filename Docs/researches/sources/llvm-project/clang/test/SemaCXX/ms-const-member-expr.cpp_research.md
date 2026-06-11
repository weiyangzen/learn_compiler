# Research: sources/llvm-project/clang/test/SemaCXX/ms-const-member-expr.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/ms-const-member-expr.cpp`
- `Purpose / integration`: Microsoft-compatibility test allowing certain const member expressions through pointers in constant-evaluation contexts.
- `Key points`: `s->E` is usable for VLA-like array bounds and via external pointer `s` in `constexpr int e1`; a side-effecting pointer producer still fails constant evaluation for `e2`; `s->sdm` is also accepted. Study note: this tracks MSVC-like treatment of static/enum members through null/unknown object expressions.
