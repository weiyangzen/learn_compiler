# Research: sources/llvm-project/lldb/unittests/Target/MemoryTagMapTest.cpp

## Purpose
This file tests generic `MemoryTagMap` behavior using the AArch64 MTE tag manager. It verifies insertion, emptiness, granule alignment, missing tags, and ranges with gaps.

## Important APIs/Data Structures
Important types are `MemoryTagMap`, `MemoryTagManagerAArch64MTE`, `std::optional<lldb::addr_t>`, and vectors of optional tags. The AArch64 manager supplies the tag granule behavior.

## Control Flow
`EmptyTagMap` inserts no tags and then one tag to check emptiness. `GetTags` queries untagged ranges, inserts tags at address zero, checks zero-length reads, aligned and unaligned ranges, reads beyond known tags, then inserts another tagged range at address 48 and verifies leading and middle gaps represented by `std::nullopt`.

## Dependencies
Dependencies include LLDB's memory tag map, the AArch64 MTE memory tag manager, gtest, and gmock container matchers.

## Integration Points
Memory tag maps support architectures with tagged memory such as AArch64 MTE. Correct gap and alignment behavior matters for debugger memory-tag read commands and process memory-tag caching.

## Risks
Granule alignment mistakes can return tags for the wrong address range. Empty-map and gap semantics must distinguish "no tags available" from "known untagged granule" represented by `std::nullopt`.

## Test/Build Signals
Signals are exact container equality for optional tag vectors across aligned, unaligned, empty, and gapped ranges.
