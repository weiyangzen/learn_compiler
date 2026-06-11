# Research: sources/llvm-project/clang/test/SemaCXX/cxx2a-lambda-equals-this.cpp

Source group: `group-006069-2f5f4099b636`
Grouped report: `Docs/researches/groups/group-006069-2f5f4099b636_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx2a-lambda-equals-this.cpp`
Purpose: tiny positive regression for `[=, this]` capture. Important detail is deleted copy ctor on `A`, ensuring `[=, this]` does not copy the object, while member access verifies the capture still binds correctly. Integration role is semantic smoke test for the C++20 capture syntax.
