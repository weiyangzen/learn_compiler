# Research: sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-unique-ptr.cpp

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-unique-ptr.cpp`
Tests the dedicated diagnostic for `std::unique_ptr<T[]>` direct indexing. A fake `unique_ptr` only exposes `operator[]`; the rule intentionally allows `p1[0]` but warns on variable, nonzero constant, and computed indices because bounds are unavailable. Integration role is container-specific warning policy.
