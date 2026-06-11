# Research: sources/llvm-project/clang/test/CodeGenCXX/alloc-size.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/alloc-size.cpp`
- Purpose: Verifies that `alloc_size` attributes inform `__builtin_object_size` through ordinary functions, templates, member functions, default arguments, and cleanups.
- Key points: `my_malloc`, `my_calloc`, templated allocation helpers, member `C::my_malloc/my_calloc`, and `alloc_size_with_cleanups::my_malloc` all allow compile-time folding of object sizes; tests also show parameter indexing on member functions accounts for implicit `this`. Study note: the bodies are mostly unnecessary because the builtin relies on declarations plus `alloc_size` metadata.
