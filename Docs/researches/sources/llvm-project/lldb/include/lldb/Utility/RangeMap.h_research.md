# Research: sources/llvm-project/lldb/include/lldb/Utility/RangeMap.h

## Purpose
`RangeMap.h` provides template data structures for sorted address/range collections, range-data associations, overlap lookup, and address-to-data arrays. LLDB uses these containers where compact, searchable interval metadata is needed.

## Important APIs/Data Structures
`Range<B,S>` stores `base` and `size` with containment, intersection, union, sorting, sliding, and shrinking helpers. `RangeVector<B,S,N>` stores `Range` entries in `llvm::SmallVector`, with append/insert/remove/sort/combine and binary-search lookup. `RangeData<B,S,T>` adds a payload, while `AugmentedRangeData` adds upper-bound augmentation. `RangeDataVector` stores augmented payload ranges with combining, lookup by containing/following/starting addresses, and recursive overlap search. `AddressData<B,T>` and `AddressDataArray<B,T,N>` store point-address payloads with sorted lookup.

## Control Flow
Clients append ranges, sort them, optionally combine adjacent compatible ranges, then perform binary searches for containing or intersecting entries. Range-data vectors compute upper bounds after sorting so recursive searches can skip subtrees that cannot contain the queried address.

## Dependencies
The header depends on standard algorithm/vector, LLVM `SmallVector`, and LLDB private definitions.

## Integration Points
These templates are suitable for symbol, line table, unwind, memory region, address map, and debug-info metadata where LLDB maps addresses or offsets to typed records. They are header-only to support arbitrary base, size, and payload types.

## Risks
Lookup routines generally assume sorted entries; failing to call `Sort` can return incorrect results. Adjacent range combining depends on equality or comparator semantics for payloads. Overflow at `base + size` can corrupt containment and end calculations. Template instantiations can grow compile times and error messages.

## Test/Build Signals
Tests should cover empty ranges, adjacency, overlap/intersection, sorting, insertion with combination, binary search edge addresses, augmented multi-match lookup, overflow-adjacent values, and payload-combine behavior. Compile coverage across common integer and payload types is important.
