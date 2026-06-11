# Research: sources/llvm-project/clang/test/Analysis/return-ptr-range.cpp

Source group: `group-005045-4f4465489b93`
Grouped report: `Docs/researches/groups/group-005045-4f4465489b93_research.md`

## `sources/llvm-project/clang/test/Analysis/return-ptr-range.cpp`
Purpose: warning tests for `alpha.security.ReturnPtrRange`, which reports returned pointers that point outside their original object. It covers globals, locals, templated `end()` idioms, member-held start/finish iterators, symbolic indexes, arrays of structs, and a historical `std::move(*(buf + 3))` crash case.

Important symbols/configuration: `conjure_index()` drives symbolic out-of-range offsets; notes on `arr` and `buffer` describe original object extents. `end(T (&arr)[N])` and `Iterable::end()` are explicitly allowed one-past-the-end returns, while `BadIterable::end()` and `test_idx_sym` intentionally exceed bounds and must warn with index details.

Dependencies/integration role: depends on `core` and `alpha.security.ReturnPtrRange` with text diagnostics. It specifies not only the warning condition but also the note trail that identifies the original object and offending index.

Risks/study notes: the checker must distinguish valid one-past-end iterators from true overflow returns, which is the central precision challenge. The file is a good map of acceptable container-like patterns vs bad custom iterator math.
