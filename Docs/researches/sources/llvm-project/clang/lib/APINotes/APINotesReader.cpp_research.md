# Research: sources/llvm-project/clang/lib/APINotes/APINotesReader.cpp

Source group: `group-004819-2173a2f8cfca`
Grouped report: `Docs/researches/groups/group-004819-2173a2f8cfca_research.md`

## `sources/llvm-project/clang/lib/APINotes/APINotesReader.cpp`
- Purpose: deserializes the binary `.apinotes` bitstream into lookup tables for Objective-C, C++, global, tag, and typedef annotations, then answers version-aware queries through `APINotesReader`.
- Important symbols: `ReadVersionTuple`, `ReadCommonEntityInfo`, `ReadCommonTypeInfo`, `ReadVariableInfo`, `ReadParamInfo`, `ReadFunctionInfo`, and many `*TableInfo` readers define the binary layout contract; `APINotesReader::Implementation` owns the parsed tables and block readers; `VersionedInfo<T>` chooses the entry to expose for a requested Swift version.
- Dependencies: tightly coupled to `APINotesFormat.h` record/block IDs and `clang/APINotes/Types.h` data structures; uses LLVM bitstream parsing plus `OnDiskIterableChainedHashTable`.
- Integration role: this is the binary-consumption half of the APINotes pipeline, matching `APINotesWriter.cpp` field-for-field and powering name/selector/context lookups such as `lookupObjCMethod`, `lookupGlobalFunction`, `lookupTag`, and `lookupNamespaceID`.
- Risks: parsing is pointer-arithmetic-heavy with limited explicit bounds checking in this file; format symmetry with the writer is manual, so bit packing/order drift would be catastrophic; many invariants are debug-only `assert`s; block readers are repetitive, so new block additions must stay mechanically consistent.
- Study notes: unknown blocks/records are skipped for forward compatibility; all semantic lookup first goes through identifier/selector/context ID indirection; the Swift-version selection logic is subtle and worth reading alongside the writer’s version ordering.
