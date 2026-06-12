# Research: sources/llvm-project/lldb/include/lldb/Target/MemoryTagMap.h

## Purpose
`MemoryTagMap.h` defines a sparse memory-tag lookup helper. It records tags for granule-aligned addresses and returns optional per-granule tags for arbitrary ranges.

## Important APIs/Data Structures
`MemoryTagMap` stores `std::map<lldb::addr_t, lldb::addr_t> m_addr_to_tag` and a `const MemoryTagManager *m_manager`. Public APIs include the constructor, `InsertTags`, `Empty`, and `GetTags`. A private `GetTag` looks up an aligned granule address.

## Control Flow
Callers insert a vector of tags starting at a granule-aligned, tag-stripped address. Later `GetTags(addr, len)` uses the manager to remove tag bits and align the requested range to granules, then returns a vector of `std::optional<addr_t>`. Empty output means no tags were found anywhere in the range; present `nullopt` entries represent untagged holes inside a partially tagged range.

## Dependencies
The header depends on `MemoryTagManager`, LLDB private declarations, `<map>`, and `<optional>`.

## Integration Points
This helper supports commands or renderers that annotate large memory dumps where only some subranges are memory-tagged.

## Risks
The manager pointer must be non-null and outlive the map. Insert addresses are expected to be aligned and tag-stripped; violating that can make later lookups miss. `InsertTags` takes the vector by value in the declaration, which may copy unless optimized at call sites.

## Test/Build Signals
Tests should cover empty maps, contiguous inserted tags, holes, unaligned/tagged query addresses, zero-length lookups, and behavior when only part of a requested range has tags.
