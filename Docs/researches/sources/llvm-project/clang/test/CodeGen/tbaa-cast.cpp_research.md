# Research: sources/llvm-project/clang/test/CodeGen/tbaa-cast.cpp

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/tbaa-cast.cpp`
Purpose: ensures lvalues built through casts still get the destination type’s TBAA. `foo` casts `p->bytes` to `V*` and stores to `n`, so the store should carry `V::n` metadata rather than char-array metadata. Risk is precision loss after reinterpret-style casts.
