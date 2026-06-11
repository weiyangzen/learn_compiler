# Research: sources/llvm-project/clang/test/CodeGenCXX/atomic-inline.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/atomic-inline.cpp`
- Purpose: Checks inline lowering of `__atomic_*` operations on aligned 8-byte and 16-byte aggregates, including CPUs without `cx16`.
- Key points: `AM8` and `AM16` drive `load atomic`, `store atomic`, and `cmpxchg` on `i64`/`i128` in `load8/store8/cmpxchg8` and `load16/store16/cmpxchg16`; `core2` is checked separately. Study note: this focuses on frontend IR selection, not final backend lock-free legality.
