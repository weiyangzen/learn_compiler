# Research: sources/llvm-project/llvm/lib/ABI/Types.cpp

Source group: `group-006249-48c7769b0371`
Grouped report: `Docs/researches/groups/group-006249-48c7769b0371_research.md`

## `sources/llvm-project/llvm/lib/ABI/Types.cpp`
This file implements emptiness predicates for ABI record/field metadata. `RecordType::isEmpty()` rejects flexible array members, polymorphic records, and virtual bases, then recursively checks bases and fields; `FieldInfo::isEmpty()` treats unnamed bitfields and zero-width bitfields as empty, strips chains of single-element arrays, and recurses into record types or zero-sized scalars. Dependencies are `Types.h` plus LLVM casting; integration role is support logic for ABI layout/classification decisions. Risks/study notes: array unwrapping only collapses size-1 arrays, so emptiness behavior is intentionally structural rather than fully general.
