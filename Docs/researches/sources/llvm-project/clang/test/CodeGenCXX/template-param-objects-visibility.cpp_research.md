# Research: sources/llvm-project/clang/test/CodeGenCXX/template-param-objects-visibility.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/template-param-objects-visibility.cpp`
Companion visibility test for synthesized template parameter objects: a hidden-visibility structural type `HN` should yield a hidden constant object for `g<HN{"b"}>()`. Small file, but it protects visibility propagation into compiler-generated NTTP storage.
