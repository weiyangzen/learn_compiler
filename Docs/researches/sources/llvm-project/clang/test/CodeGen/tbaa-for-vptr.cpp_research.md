# Research: sources/llvm-project/clang/test/CodeGen/tbaa-for-vptr.cpp

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/tbaa-for-vptr.cpp`
Purpose: checks TBAA for vtable pointer loads/stores. `CreateA`, `CallFoo`, and `A`’s constructor should carry a special “vtable pointer” tag when optimization or ThreadSanitizer requires TBAA, but plain non-TSan/no-opt runs should omit it. Risk is either missing vptr metadata in important modes or over-emitting it in modes that intentionally suppress TBAA.
