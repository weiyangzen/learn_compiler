# Research: sources/llvm-project/llvm/include/llvm/CAS/CASReference.h

Source group: `group-006167-d295c5456bf4`
Grouped report: `Docs/researches/groups/group-006167-d295c5456bf4_research.md`

## `sources/llvm-project/llvm/include/llvm/CAS/CASReference.h`
- Purpose: defines lightweight internal references to objects in an `ObjectStore`, separated into unloaded `ObjectRef` and loaded `ObjectHandle`.
- Key symbols: `ReferenceBase`, `ObjectRef`, `ObjectHandle`, DenseMap sentinel support, debug printing, and guarded extraction of internal refs.
- Integration/risk/study: ABI-breaking checks enforce same-store comparisons and extraction; references are intentionally opaque except to `ObjectStore`, allowing lazy loading and compact storage.
