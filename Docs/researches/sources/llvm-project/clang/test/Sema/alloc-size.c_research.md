# Research: sources/llvm-project/clang/test/Sema/alloc-size.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/alloc-size.c`
Broad validator for `alloc_size`. It rejects missing/invalid/bounds-broken arguments, non-pointer returns, K&R/non-function misuse, non-integer parameters, and oversized constant expressions; it also covers function pointers and typedef placement, plus assignment compatibility between attributed and unattributed function pointers. Study note: this file shows `alloc_size` does not participate in function type identity for assignment warnings.
