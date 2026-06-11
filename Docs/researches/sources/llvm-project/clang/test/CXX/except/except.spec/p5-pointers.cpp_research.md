# Research: sources/llvm-project/clang/test/CXX/except/except.spec/p5-pointers.cpp

Source group: `group-005096-fd7471c722b4`
Grouped report: `Docs/researches/groups/group-005096-fd7471c722b4_research.md`

## `sources/llvm-project/clang/test/CXX/except/except.spec/p5-pointers.cpp`
- Assignment and initialization compatibility test for function pointers, references, pointer-returning functions, and member-function pointers under dynamic specs / `noexcept`. It also checks out-of-class member definition matching.
- Symbols `s1`–`s12`, `Str1::f`, and locals `t1`–`t12` encode the compatibility lattice. Integration role is type conversion checking; study note is that thrown-type “superset” rules apply, but nested function types must still match exactly.
