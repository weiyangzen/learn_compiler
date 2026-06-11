# Research: sources/llvm-project/clang/test/CodeGenCXX/static-init-4.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/static-init-4.cpp`
Simple constant-initialization test for a union holding a vector type. The visible configuration is `-std=c++11` on Linux, and the check ensures the union global is emitted with the expected `<4 x float>` constant payload. It is mainly useful when reviewing aggregate constant-lowering for vector/union combinations.
