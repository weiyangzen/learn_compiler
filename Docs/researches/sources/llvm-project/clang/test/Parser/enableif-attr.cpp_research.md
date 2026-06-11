# Research: sources/llvm-project/clang/test/Parser/enableif-attr.cpp

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/enableif-attr.cpp`
- Purpose: ensures `enable_if` attributes do not hide K&R-style invalid parameter lists when parsing as C.
- Key details: `f1` and `f2` use typeless parameter lists plus an attribute, expecting the standard “only allowed in a function definition” error.
- Integration/risk/study notes: parser must not let trailing attributes reclassify invalid declarators.
