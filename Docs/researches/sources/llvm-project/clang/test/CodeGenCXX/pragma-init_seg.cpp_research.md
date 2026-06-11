# Research: sources/llvm-project/clang/test/CodeGenCXX/pragma-init_seg.cpp

Source group: `group-005793-3b0d54551f78`
Grouped report: `Docs/researches/groups/group-005793-3b0d54551f78_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/pragma-init_seg.cpp`
MSVC `#pragma init_seg` lowering test for `compiler`, `lib`, `user`, and custom section `.asdf`, including anonymous globals, `selectany`, and template statics. Key integration points are `@llvm.global_ctors`, COMDAT selection, sectioned init-function pointers, and `@llvm.used` preservation.
