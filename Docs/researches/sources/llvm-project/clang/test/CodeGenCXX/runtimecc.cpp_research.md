# Research: sources/llvm-project/clang/test/CodeGenCXX/runtimecc.cpp

Source group: `group-005794-ac6c95118eb8`
Grouped report: `Docs/researches/groups/group-005794-ac6c95118eb8_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/runtimecc.cpp`
Ensures compiler-synthesized runtime calls on `armv7-apple-darwin` use the ABI-selected calling convention and expected attributes (`nounwind`, `noreturn`). It covers global destruction registration, exception allocation/throw, and global init wrapper emission, making it a concise study case for runtime call synthesis rather than user-authored calls.
