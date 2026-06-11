# Research: sources/llvm-project/clang/test/Analysis/malloc-refcounted.c

Source group: `group-005042-8bcd702b37d3`
Grouped report: `Docs/researches/groups/group-005042-8bcd702b37d3_research.md`

## `sources/llvm-project/clang/test/Analysis/malloc-refcounted.c`
- Purpose: tests interaction between refcount-style atomic decrement patterns and use-after-free detection.
- Key configuration: `core,unix.Malloc`.
- Important symbols: `SomeData`, `alloc_data`, `put_data`, `dec_refcounter`, `put_data_nested`, `put_data_uncond`, `put_data_unrelated_atomic`.
- Dependencies: C11 atomics (`__c11_atomic_store/fetch_sub`).
- Integration role: ensures the checker recognizes conditional frees based on refcount transitions and still diagnoses unconditional frees.
- Risks/study notes: `test_no_uaf_atomic_after` actually expects a UAF despite the name prefix; the key distinction is that the free already happened before the atomic op.
