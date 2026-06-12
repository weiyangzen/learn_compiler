# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/hashmap.c

## Purpose
Unit-tests libbpf's userspace hashmap implementation for integer keys, pointer keys, multimap collision handling, deletion, iteration, and empty-map behavior.

## Important APIs/Data Structures
Uses `struct hashmap`, `struct hashmap_entry`, `hashmap__new/free/add/set/update/insert/append/find/delete/clear`, iteration macros, custom hash/equality callbacks, and expected capacity helpers.

## Control Flow
Subtests populate maps, verify add/update semantics and old key/value reporting, iterate globally and by key, delete entries safely during iteration, test pointer-string API behavior, force collisions for multimap coverage, and verify empty maps reject find/delete and produce no iterator entries.

## Dependencies
Depends only on selftest harness and libbpf's `bpf/hashmap.h`; no kernel BPF program is loaded.

## Integration Points
Protects libbpf internal utility behavior used by higher-level loaders and helpers.

## Risks
Capacity expectations encode current growth policy. The integer test uses a bitmask and therefore assumes `ELEM_CNT` remains within 64 bits.

## Test/Build Signals
Passing signals are correct sizes/capacities, expected `-ENOENT` and `-EEXIST` returns, correct old values, complete iteration masks, successful deletions, and no entries in empty/cleared maps.
