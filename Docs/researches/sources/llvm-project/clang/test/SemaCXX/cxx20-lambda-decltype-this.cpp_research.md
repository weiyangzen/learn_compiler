# Research: sources/llvm-project/clang/test/SemaCXX/cxx20-lambda-decltype-this.cpp

Source group: `group-006069-2f5f4099b636`
Grouped report: `Docs/researches/groups/group-006069-2f5f4099b636_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx20-lambda-decltype-this.cpp`
Purpose: focused C++20 test for using `this` inside `decltype`/template parameter contexts within lambdas. Important symbols are the `PR45881` structs `A/B/C` and lambdas with dependent default NTTP/type expressions like `decltype(TT()(this))`. Integration role is parser/Sema correctness for dependent expressions involving `this` inside generic lambdas.
