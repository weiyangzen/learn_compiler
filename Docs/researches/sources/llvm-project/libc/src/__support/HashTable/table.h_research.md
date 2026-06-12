# Research: sources/llvm-project/libc/src/__support/HashTable/table.h

## Purpose
Implements a resizable monotonic hash table for C `ENTRY` records using SwissTable-like control bytes, grouped probing, and randomized hashing.

## Important APIs/Data Structures
Key structures are `ProbeSequence`, `HashTable`, and `FullTableIterator`. Important APIs include `HashTable::allocate`, `deallocate`, `find`, `insert`, `grow`, `unsafe_insert`, iterators, and control-byte helpers. Storage layout places entries before the `HashTable` header and control bytes after it.

## Control Flow
Lookup hashes the key, derives a 7-bit secondary hash, and probes groups using triangular increments until it finds matching control bytes or an available slot. Insert reuses lookup, returns existing entries unchanged, grows when full, and otherwise writes control byte plus key/data. Grow allocates a larger randomized table and reinserts all occupied entries.

## Dependencies
It depends on stdint and `ENTRY` headers, bit/new helpers, `HashTable/bitmask.h`, allocation checking, hashing, attributes/config/optimization macros, safe memory-size arithmetic, string comparison, and string length utilities.

## Integration Points
This is the storage engine for libc hash-search APIs that operate on `ENTRY` key/data pairs.

## Risks
The table is monotonic: there is no deletion. The memory layout uses pointer arithmetic before the `HashTable` object, so allocation/deallocation offsets must stay exact. Control-byte duplication at the end is required for full group loads. Insert growth deallocates the old table after successful migration. No internal locking is present.

## Test/Build Signals
Tests should cover allocation overflow guards, small capacities, lookup misses and hits, duplicate insert behavior, growth and migration, iterator coverage, collision-heavy keys, SIMD/generic backends, and null allocation failure handling.
