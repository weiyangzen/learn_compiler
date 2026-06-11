# Research: sources/llvm-project/clang/test/Sema/address-packed-member-memops.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/address-packed-member-memops.c`
Positive test that memops on packed subobjects do not trigger packed-member address warnings. `foo()` passes `&a.b` to `memcpy/memmove/memset/memcmp`, distinguishing whole-object memory operations from typed access through potentially misaligned member pointers. It integrates with Sema’s packed-member warning suppression rules; study note: this file is about operation context, not layout legality.
