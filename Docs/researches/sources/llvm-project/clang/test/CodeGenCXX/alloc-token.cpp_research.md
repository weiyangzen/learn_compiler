# Research: sources/llvm-project/clang/test/CodeGenCXX/alloc-token.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/alloc-token.cpp`
- Purpose: Broader `-fsanitize=alloc-token` test for malloc-like libc calls, operator new variants, size-returning allocators, array new, and exception-path `invoke` sites.
- Key points: `test_malloc_like`, `test_operator_new*`, `test_new*`, `test_size_returning_new`, and `test_exception_handling_new` check metadata attachment on plain calls and invokes; `posix_memalign` is explicitly noted as unsupported. Risks/study notes: the file mixes C and C++ allocators and shows that metadata survives nothrow, aligned, array, and exceptional call forms.
