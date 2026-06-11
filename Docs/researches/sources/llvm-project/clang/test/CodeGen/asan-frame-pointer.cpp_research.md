# Research: sources/llvm-project/clang/test/CodeGen/asan-frame-pointer.cpp

Source group: `group-005751-d81bd8b0a1a9`
Grouped report: `Docs/researches/groups/group-005751-d81bd8b0a1a9_research.md`

## `sources/llvm-project/clang/test/CodeGen/asan-frame-pointer.cpp`
Purpose: verifies how `-mframe-pointer` propagates to synthesized ASan ctor/dtor attributes. Important configuration is `none`, `non-leaf`, and `all`; checked symbols are `asan.module_ctor` and `asan.module_dtor`. Integration role is interaction between target codegen flags and sanitizer-generated functions; risk is losing frame-pointer policy on synthesized routines.
