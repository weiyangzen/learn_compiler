# Research: sources/llvm-project/clang/test/CodeGen/attr-no-outline.c

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-no-outline.c`
Purpose: covers `[[clang::no_outline]]` and `-mno-outline` across C and C++, including top-level functions, blocks, lambdas, member functions, templates, and non-prototype C functions. Important configuration is `TEST_ATTR`, `-fblocks`, and the split `C`/`CXX` prefixes. Integration role is attribute reach and inheritance across synthesized closures; risk is broad because multiple entity kinds share attribute-set numbering.
