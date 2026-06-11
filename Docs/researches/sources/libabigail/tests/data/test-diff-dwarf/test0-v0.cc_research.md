# Research: sources/libabigail/tests/data/test-diff-dwarf/test0-v0.cc

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-dwarf/test0-v0.cc`
Baseline C++ class-layout/vtable-ish fixture. It defines base classes `B0S0`, `B0S1`, derived classes `S0`, `S1`, and entry point `foo(S0&, S1*)`; ABI-relevant pieces are data members, inheritance, and member accessibility. Study note: compare with `test0-v1.cc` for added base member, access change, and new accessor.
