# Research: sources/llvm-project/clang/test/AST/ByteCode/lifetimes.cpp

Source group: `group-005012-7bdeffaf028c`
Grouped report: `Docs/researches/groups/group-005012-7bdeffaf028c_research.md`

## `sources/llvm-project/clang/test/AST/ByteCode/lifetimes.cpp`
Focused lifetime regression suite under C++20. It covers use-after-scope through saved pointers/references, reference members bound to temporaries, move-function behavior with temporaries in members, pseudo-destructor lifetime end, returning pointers to dead parameters, double-destruction of temporaries, and dead-object member calls; role is core lifetime diagnostics for the bytecode interpreter, with several comments noting diagnostic differences between interpreters.
