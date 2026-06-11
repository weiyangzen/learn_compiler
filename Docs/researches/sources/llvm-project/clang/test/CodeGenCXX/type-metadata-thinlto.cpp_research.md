# Research: sources/llvm-project/clang/test/CodeGenCXX/type-metadata-thinlto.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/type-metadata-thinlto.cpp`
Checks that with split ThinLTO units, the extracted module still contains a `linkonce_odr` vtable for `A`. The `LTOUNIT` bitcode-analyzer check also validates the LTO unit flag state. This is pipeline coverage for split-unit ThinLTO setup.
