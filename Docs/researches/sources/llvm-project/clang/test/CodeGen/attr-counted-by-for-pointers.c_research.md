# Research: sources/llvm-project/clang/test/CodeGen/attr-counted-by-for-pointers.c

Source group: `group-005752-f818df424cae`
Grouped report: `Docs/researches/groups/group-005752-f818df424cae_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-counted-by-for-pointers.c`
- Purpose: CodeGen regression test for pointer fields annotated with `__counted_by__` and `__sized_by__`, checking both sanitizer insertion and `__builtin_dynamic_object_size` lowering.
- Important symbols/configuration: `WITH_ATTRS` gates `__counted_by`/`__sized_by`; `__bdos(P)` wraps `__builtin_dynamic_object_size(P, 0)`; `annotated_ptr`, `annotated_sized_ptr`, and `pr151236_struct` are the core layouts. Runs use `-fexperimental-late-parse-attributes`, `-fstrict-flex-arrays=3`, and optional `-fsanitize=array-bounds,object-size,local-bounds`.
- Dependencies: Expected IR relies on UBSan handlers like `__ubsan_handle_out_of_bounds_abort`, LLVM intrinsics like `llvm.smax.*`, and TBAA metadata. The test is entirely driven by `%clang_cc1` plus `FileCheck`.
- Integration role: Exercises how Clang propagates counted/sized metadata through direct indexing (`test1`), casted pointer arithmetic (`test2`, `test5`, `test7`), repeated address-of/deref forms (`test3`), and dynamic size queries from interior pointers (`test6`, `test9`, `test10`).
- Risks: This area is sensitive to canonicalization changes. Casts through `char *`, pointer decay, negative count handling, and small counter types (`short a_count`) can silently change dynamic-size reasoning or sanitizer coverage.
- Study notes: The visible pattern is that annotated cases produce bounds checks and size expressions derived from the count field, while unannotated cases usually collapse to `-1`/unknown size. The test also checks that some syntactic rewrites preserve annotation knowledge, while others intentionally break it.
