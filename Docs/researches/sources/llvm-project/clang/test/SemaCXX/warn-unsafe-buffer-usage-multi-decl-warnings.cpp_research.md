# Research: sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-multi-decl-warnings.cpp

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-multi-decl-warnings.cpp`
Broad warning matrix for multi-decl propagation across local assignments, chains, cycles, pointer arithmetic, `typeid`, negative indexing, and fixable vs unfixable RHS/LHS cases. The stub `std::type_info` is present only for `typeid` paths. Main risk/study value is in the many `FIXME` cases showing where assignment edges are understood for diagnostics but not safe for automatic rewrites.
