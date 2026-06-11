# Research: sources/llvm-project/clang/test/CodeGenCXX/static-data-member-single-emission.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/static-data-member-single-emission.cpp`
Ensures a templated static data member with dynamic initialization is emitted once even if referenced from multiple function templates and explicitly instantiated later. The checks focus on a single `llvm.global_ctors` entry and a single store to `the_count`. Integration-wise this guards duplicate dynamic-initializer emission and is relevant to COMDAT/ODR refactors.
