# Research: sources/llvm-project/clang/test/CXX/temp/temp.spec/no-body.cpp

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/CXX/temp/temp.spec/no-body.cpp`
Negative parser/recovery test for malformed explicit instantiations and out-of-scope specializations, run across C++98/C++11 and `-fixit`. Symbols `f/g/x/y`, `f0/g0/x0/y0`, and namespace blocks like `good`, `unsupported`, `args_bad` check that Clang diagnoses “instantiation with body”, wrong scope, and recovery paths as if the user meant a definition or specialization.
