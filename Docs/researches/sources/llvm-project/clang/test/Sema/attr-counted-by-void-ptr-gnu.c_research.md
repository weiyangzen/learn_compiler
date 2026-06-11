# Research: sources/llvm-project/clang/test/Sema/attr-counted-by-void-ptr-gnu.c

Source group: `group-006048-b2057e6615c2`
Grouped report: `Docs/researches/groups/group-006048-b2057e6615c2_research.md`

## `sources/llvm-project/clang/test/Sema/attr-counted-by-void-ptr-gnu.c`
Purpose: documents GNU-extension treatment of `void*` with `counted_by` and `counted_by_or_null`, including actual use sites. Important symbols are `test_*_void_ptr_*` structs plus rvalue/assignment/call/pointer-arithmetic helper functions; `__sized_by` is used as the warning-suppression comparison point. Integration role: ensures Clang warns only under `-Wpointer-arith`, stays quiet in bounds-safety mode, and still treats such declarations as usable typed pointers. Study note: this is one of the few tests that checks post-declaration use rather than declaration legality alone.
