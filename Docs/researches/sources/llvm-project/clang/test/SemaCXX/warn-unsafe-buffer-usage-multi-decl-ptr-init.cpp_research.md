# Research: sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-multi-decl-ptr-init.cpp

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-multi-decl-ptr-init.cpp`
Warning/`-verify` counterpart of the previous file: it checks which declarations get unsafe-pointer warnings and which note text describes required `std::span` propagation. The scenarios are the same pointer-init chains, RHS/LHS propagation, grouping, and a crash regression. Study note: `rhs_span3` explicitly records a missing fixit case.
