# Research: sources/llvm-project/clang/test/Analysis/NewDelete-checker-test.cpp

Source group: `group-005035-233998162bcf`
Grouped report: `Docs/researches/groups/group-005035-233998162bcf_research.md`

## `sources/llvm-project/clang/test/Analysis/NewDelete-checker-test.cpp`
Large coverage test for `cplusplus.NewDelete` and leak checker behavior. It spans standard/global/placement/nothrow `new`, zero-sized allocations, use-after-delete in arguments/`this`, const-pointer escapes, uninitialized delete/free, simple `shared_ptr`-like ownership, double deletes, NTTP allocator/deallocator matching, union-contained `unique_ptr`, and mutually-exclusive bug/leak scenarios. Integration role is broad semantic regression coverage for C++ dynamic memory modeling.
