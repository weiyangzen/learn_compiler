# Research: sources/llvm-project/clang/test/AST/ByteCode/cxx98.cpp

Source group: `group-005012-7bdeffaf028c`
Grouped report: `Docs/researches/groups/group-005012-7bdeffaf028c_research.md`

## `sources/llvm-project/clang/test/AST/ByteCode/cxx98.cpp`
Pre-C++11 constant-expression regression coverage under `-std=c++98`. It checks reference-to-const NTTP rejection, recursive const initialization/VLA extension behavior, VLA from non-const global `NCI`, parse/constructor errors in `V`, static data member template extension diagnostics, `_Static_assert` on non-const/global data and division-by-zero constant init, plus an inactive-union-member ltor read case gated by `__SIZEOF_INT128__`; integration role is ensuring legacy language mode still produces correct old-style ICE diagnostics.
