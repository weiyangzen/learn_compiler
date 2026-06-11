# Research: sources/llvm-project/clang/test/CodeGenCXX/sparcv9-abi.cpp

Source group: `group-005794-ac6c95118eb8`
Grouped report: `Docs/researches/groups/group-005794-ac6c95118eb8_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/sparcv9-abi.cpp`
Simple ABI-lowering test on SPARCv9: POD `pod` is passed in an `i64` aggregate form, while non-POD `notpod` is passed indirectly by pointer. It isolates the classic ABI distinction between trivial and non-trivial records.
