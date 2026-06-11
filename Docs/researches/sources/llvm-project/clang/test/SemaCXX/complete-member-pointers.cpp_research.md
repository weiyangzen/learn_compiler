# Research: sources/llvm-project/clang/test/SemaCXX/complete-member-pointers.cpp

Source group: `group-006064-e189ba78c6a0`
Grouped report: `Docs/researches/groups/group-006064-e189ba78c6a0_research.md`

## `sources/llvm-project/clang/test/SemaCXX/complete-member-pointers.cpp`
Purpose: tests `-fcomplete-member-pointers` requirement that the base class be complete. Important symbols: incomplete `S`, typedef `t`, `foo`, `S2`, templated `S3`. Dependencies/config: `-fcomplete-member-pointers`. Integration role: rejects member-pointer declarations rooted in incomplete non-dependent classes while allowing complete and dependent forms. Risks/study notes: flag-specific semantic gate.
