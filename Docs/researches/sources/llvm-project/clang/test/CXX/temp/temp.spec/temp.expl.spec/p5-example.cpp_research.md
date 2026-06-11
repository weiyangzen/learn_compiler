# Research: sources/llvm-project/clang/test/CXX/temp/temp.spec/temp.expl.spec/p5-example.cpp

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/CXX/temp/temp.spec/temp.expl.spec/p5-example.cpp`
Standards-example syntax test for members of explicitly specialized class templates and their nested classes/templates. It shows where `template<>` is omitted (`A<int>::f`, `A<char>::B::f`) and where it must still appear for member class templates; the final two cases are deliberate counterexamples.
