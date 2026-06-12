# Research: sources/llvm-project/libc/test/src/__support/HashTable/group_test.cpp

## Purpose
This file tests hash table control-byte group matching and available-slot masking.

## Important APIs/Data Structures
`Group::load(array.data)` loads an aligned control-byte group. `match_byte(target)` returns an iterable bitmask of matching bytes, and `mask_available()` returns available slots marked by the high-bit sentinel. `ByteArray` provides `alignas(Group)` storage.

## Control Flow
`Match` fills a group with randomly selected bytes from four target values, records expected appearances, then checks that each target's bitmask iterates the exact stored positions. `MaskAvailable` places an `0x80` byte at each possible position in turn, fills other slots from non-available or later-available samples, and checks the lowest available slot is reported correctly.

## Dependencies
It depends on `HashTable/bitmask.h`, `CPP/bit.h`, `rand`, stdint proxy headers, libc config macros, and the unit test framework.

## Integration Points
Group matching is the metadata scan primitive for libc's hash table implementation. These tests support table insertion and lookup behavior by validating control-byte scans in isolation.

## Risks
Randomness is generated through libc `rand` without an explicit seed in this file, so generated patterns are deterministic only to the extent `rand` initialization is stable. The test validates byte matching and availability metadata, not full probing chains.

## Test/Build Signals
Passing shows group load, target-byte matching, available-slot detection, and iterable mask behavior agree for every group slot.
