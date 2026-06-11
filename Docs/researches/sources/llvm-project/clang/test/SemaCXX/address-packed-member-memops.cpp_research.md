# Research: sources/llvm-project/clang/test/SemaCXX/address-packed-member-memops.cpp

Source group: `group-006061-fedbe540761f`
Grouped report: `Docs/researches/groups/group-006061-fedbe540761f_research.md`

## `sources/llvm-project/clang/test/SemaCXX/address-packed-member-memops.cpp`
No-diagnostics regression that memops on a packed subobject’s address are allowed. The packed `A::b` field is intentionally passed to `memcpy`, `memmove`, `memset`, and `memcmp`; this protects Clang from over-eager packed-member address warnings in library-call contexts.
