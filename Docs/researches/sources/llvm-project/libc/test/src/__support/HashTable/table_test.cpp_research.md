# Research: sources/llvm-project/libc/test/src/__support/HashTable/table_test.cpp

## Purpose
This file tests the internal `HashTable` used for libc `hsearch` support. It covers allocation/deallocation, iteration, growth sequence behavior, insertion, lookup, resize-on-insert, and duplicate-key handling.

## Important APIs/Data Structures
The core APIs are `HashTable::allocate`, `HashTable::deallocate`, `HashTable::insert`, `HashTable::find`, `capacity_to_entries`, and iteration over `ENTRY` values. It uses `ENTRY` from hsearch support, `cpp::bit_ceil`, `randomness::next_random_seed`, and `inline_strcmp`.

## Control Flow
Allocation tests create tables with varied capacity hints and verify lookup misses. Iteration inserts 512 generated two-byte keys and ensures each data value appears once. Growth tests repeatedly compute new capacities from high load hints and assert monotonic growth. Insertion fills a table to capacity, triggers growth with one extra insert, verifies present and absent keys, then re-inserts duplicate keys and confirms old data is preserved.

## Dependencies
It depends on `CPP/bit.h`, hash table randomness and table headers, libc config macros, and the unit test framework. Build registration marks this as `UNIT_TEST_ONLY`.

## Integration Points
This test backs libc search APIs by validating the underlying table used by `hcreate`/`hsearch`-style storage. It also connects group metadata helpers to full table behavior.

## Risks
The data pointer values are synthetic and use casts from integers or local key buffers, so the test validates table mechanics rather than ownership. It does not test deletion, error reporting, or pathological collision distributions beyond selected generated keys.

## Test/Build Signals
Passing indicates table allocation, growth, iteration, lookup, insertion fast paths, and duplicate insertion semantics work for representative capacities.
