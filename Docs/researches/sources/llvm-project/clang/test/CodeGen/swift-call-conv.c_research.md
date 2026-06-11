# Research: sources/llvm-project/clang/test/CodeGen/swift-call-conv.c

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/swift-call-conv.c`
Purpose: minimal check that Clang maps Swift attributes to LLVM call conventions on Windows targets. `f` should be `swiftcc`, and `f_async` should be `swifttailcc`. Risk is frontend attribute translation drift.
