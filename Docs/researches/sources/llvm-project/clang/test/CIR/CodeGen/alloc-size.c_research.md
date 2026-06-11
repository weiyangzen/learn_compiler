# Research: sources/llvm-project/clang/test/CIR/CodeGen/alloc-size.c

Source group: `group-005052-e6f12259ac37`
Grouped report: `Docs/researches/groups/group-005052-e6f12259ac37_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/alloc-size.c`
- Purpose: verifies preservation of `alloc_size` attributes on direct calls, function pointers, and typedef-based function pointer types.
- Key symbols: `my_malloc`, `my_calloc`, `malloc_function_pointer`, `calloc_function_pointer`, typedefs `my_malloc_fn_pointer_type` / `my_calloc_fn_pointer_type`, and the three caller functions.
- Configuration: checks CIR call attributes like `allocsize = array<i32: ...>` and LLVM callsite attributes like `allocsize(0,1)`.
- Integration role: ensures semantic parameter indices are rebased correctly between declaration form and callsite form, especially for indirect calls with extra leading parameters.
- Risks/study notes: index rebasing is the fragile part; direct declarations use source parameter numbering, but LLVM call attributes reflect callee parameter positions after any hidden or non-size parameters.
