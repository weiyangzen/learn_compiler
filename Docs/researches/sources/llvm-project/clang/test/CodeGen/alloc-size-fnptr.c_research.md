# Research: sources/llvm-project/clang/test/CodeGen/alloc-size-fnptr.c

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/alloc-size-fnptr.c`
Purpose: ensures `alloc_size` propagates to call-site attributes for both direct calls and function-pointer calls, including typedef-annotated function pointer types. Important symbols/config: `my_malloc/my_calloc`, globals `malloc_function_pointer/calloc_function_pointer`, typedefs `my_malloc_fn_pointer_type/my_calloc_fn_pointer_type`, and attribute checks `allocsize(...)`; integration is frontend call-attribute synthesis from function type information. Risks/study notes: indirect-call parameter indexing differs from direct-call indexing, so pointer/typedef cases are easy to mishandle.
