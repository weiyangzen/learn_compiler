# Research: sources/llvm-project/clang/test/CodeGen/ext-vector-bool-read.cpp

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/ext-vector-bool-read.cpp`
Purpose: regression for assigning into an `ext_vector_type(32)` of `bool` without crashing IR construction. Global `v32b` and functions `test1/test2` check bitcast `<32 x i1>` pack/unpack behavior; study note is bool vectors are stored as packed integers here.
