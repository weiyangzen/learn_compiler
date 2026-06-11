# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx1y-variable-template-linkage.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx1y-variable-template-linkage.cpp`
Purpose: verifies linkage of variable template specializations, especially when instantiated on a local type. Important symbols are variable templates `x/y/z/t`, local `Foo` inside `foo()`, and two compile modes with and without exceptions; checks ensure local-type specializations become `internal` rather than `linkonce_odr`, while `static` and `const` affect linkage as expected. Risk: this is mostly about ODR/linkage correctness and is brittle to mangling/linkage policy changes around local types.
