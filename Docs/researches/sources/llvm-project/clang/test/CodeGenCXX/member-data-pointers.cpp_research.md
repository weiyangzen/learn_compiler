# Research: sources/llvm-project/clang/test/CodeGenCXX/member-data-pointers.cpp

Source group: `group-005789-0af2d96b0107`
Grouped report: `Docs/researches/groups/group-005789-0af2d96b0107_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/member-data-pointers.cpp`
Pins target-dependent LLVM representation of a global struct containing a pointer-to-data-member `param_t = int A::*`, comparing LP64 and LP32 layouts. The only active behavior is forced use of `ptr` in `test_ptr`; study note: this is a pure ABI shape test for global type lowering of member-data pointers.
