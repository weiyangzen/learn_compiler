# Research: sources/gcc/libvtv/testsuite/libvtv.cc/register_set_pair_inserts.cc

## Purpose
This runtime-API stress test is the large insertion-focused sibling of `register_set_pair.cc`. It emphasizes first-time insertions and table growth by using many more maps and only one repeat.

## Important APIs/Data Structures
- Important constants are `NUM_MAPS 40000`, `ELEMENTS_PER_MAP 100`, and `NUM_REPEATS 1`.
- It drives `__VLTChangePermission`, `__VLTRegisterPair`, and `__VLTRegisterSet` with the same synthetic key layout as the smaller test.

## Control Flow
The logic is the same as the duplicate-oriented sibling: enable write permissions, generate symbol keys, register one vtable pointer and then a set of 100 per map, and restore read-only protections when done.
The high `NUM_MAPS` value makes rehashing and memory/protection scaling the interesting behavior.

## Dependencies
It depends on the VTV runtime headers and on a system configuration that can tolerate many protected mappings.

## Integration Points
The testcase is effectively a load test for the runtime's set allocator and hash structures, complementing compiler-driven cases that register only a few classes.

## Risks
- The source explicitly notes sensitivity to `/proc/sys/vm/max_map_count`, so host kernel settings can make the test fail for environmental reasons rather than runtime bugs.

## Test/Build Signals
The expected signal is successful completion of a large number of first-time registrations; environmental mapping-limit failures are a known caveat.
