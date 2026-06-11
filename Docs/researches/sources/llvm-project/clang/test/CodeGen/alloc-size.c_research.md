# Research: sources/llvm-project/clang/test/CodeGen/alloc-size.c

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/alloc-size.c`
Purpose: extensive regression suite for how `alloc_size` informs `__builtin_object_size` and `__builtin_dynamic_object_size` on direct calls, function pointers, casts, subobject pointers, zero sizes, overflow, signed types, and non-const pointer cases. Important symbols/config: `my_malloc/my_calloc`, `OBJECT_SIZE_BUILTIN`, global `gi`, struct `Data`, and tests `test1`-`test13` plus function-pointer variants; integration is frontend object-size reasoning based on known allocator semantics. Risks/study notes: overflow handling, signed arguments, and conservative fallback behavior are explicitly encoded and easy to accidentally “optimize” into wrong constants.
