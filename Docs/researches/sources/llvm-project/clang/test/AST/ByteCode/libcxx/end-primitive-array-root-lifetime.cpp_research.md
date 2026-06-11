# Research: sources/llvm-project/clang/test/AST/ByteCode/libcxx/end-primitive-array-root-lifetime.cpp

Source group: `group-005012-7bdeffaf028c`
Grouped report: `Docs/researches/groups/group-005012-7bdeffaf028c_research.md`

## `sources/llvm-project/clang/test/AST/ByteCode/libcxx/end-primitive-array-root-lifetime.cpp`
No-diagnostics lifetime regression for libc++ range/view code. A minimal `vector` and `_ConstructTransaction` manipulate `array<2>*` storage and destroy `(__end_ - 1)` in the destructor; role is ensuring primitive-array root lifetime and copied transaction state do not cause the interpreter to treat already-dead storage as live.
