# Research: sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-fixits-assign-to-array-subscr-on-ptr.cpp

Source group: `group-006084-f5455fd44930`
Grouped report: `Docs/researches/groups/group-006084-f5455fd44930_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-fixits-assign-to-array-subscr-on-ptr.cpp`
Purpose: minimal regression that assignment through `p[5]` is recognized as a fixable use, enabling declaration conversion of `p` to `std::span`. The unsafe operation’s own rewrite is intentionally “trivially empty” in this case, so the test checks for the declaration fix-it to prove the operation was claimed. Integration role is coverage for bookkeeping in the fix-it engine. Study note: absence of extra fix-its is part of the contract.
