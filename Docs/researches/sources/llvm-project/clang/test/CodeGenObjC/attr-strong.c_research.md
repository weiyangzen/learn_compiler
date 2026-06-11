# Research: sources/llvm-project/clang/test/CodeGenObjC/attr-strong.c

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenObjC/attr-strong.c`
- Purpose: tiny Objective-C GC attribute smoke test.
- Key items: `struct s0 * __attribute__((objc_gc(strong))) g0;`, assignment `g0->a = 0`.
- Role/risk/study: minimal source likely intended just to ensure codegen accepts the attribute.
