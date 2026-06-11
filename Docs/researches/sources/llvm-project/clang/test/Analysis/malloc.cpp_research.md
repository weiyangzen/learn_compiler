# Research: sources/llvm-project/clang/test/Analysis/malloc.cpp

Source group: `group-005043-00b9b1edf079`
Grouped report: `Docs/researches/groups/group-005043-00b9b1edf079_research.md`

## `sources/llvm-project/clang/test/Analysis/malloc.cpp`
Purpose: broad regression suite for `unix.Malloc`, `cplusplus.NewDelete`, taint, and core analyzer interactions under normal and `i386` triples, with and without `TEST_INLINABLE_ALLOCATORS`. Key symbols are raw allocators, `abi::__cxa_demangle`, callback-taking APIs, destructors/temporaries, `ZERO_SIZE_PTR`, and several regression namespaces; the file’s integration role is to prove escape analysis, leak suppression, tainted-allocation diagnostics, and “no-crash” handling around overload/name collisions. Risks/study notes: multiple tests encode known modeling heuristics rather than language truth, eg callback-based frees, destructor-based leak suppression, `__cxa_demangle` escape, and the special-case mismatch between `ZERO_SIZE_PTR` handling for malloc-family vs `delete`.
