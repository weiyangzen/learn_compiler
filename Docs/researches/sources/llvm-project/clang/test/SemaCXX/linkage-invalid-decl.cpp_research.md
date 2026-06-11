# Research: sources/llvm-project/clang/test/SemaCXX/linkage-invalid-decl.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/linkage-invalid-decl.cpp`
- `Purpose / integration`: Tiny crash regression for invalid declarations during linkage computation, specifically an enum used in malformed function syntax.
- `Key points`: `inline foo(A)(enum E;` should emit a small cluster of parse/sema errors instead of recursing infinitely in linkage calculation. Study note: this is a failure-path stability test.
