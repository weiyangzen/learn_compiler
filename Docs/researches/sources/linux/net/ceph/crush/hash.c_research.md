# Research: sources/linux/net/ceph/crush/hash.c

## Purpose
Implements deterministic CRUSH hash functions used by placement selection.

## Important APIs and Data Structures
Exports-style functions are `crush_hash32()`, `crush_hash32_2()`, `crush_hash32_3()`, `crush_hash32_4()`, `crush_hash32_5()`, and `crush_hash_name()`. Internal helpers implement Robert Jenkins hash variants for one to five 32-bit inputs using `crush_hashmix`.

## Control Flow
Each public hash dispatcher checks the requested hash type. For `CRUSH_HASH_RJENKINS1`, it calls the corresponding arity helper; unknown types return zero. The helpers seed and mix fixed constants with the supplied inputs, returning a 32-bit value.

## Dependencies
Depends on CRUSH hash constants from kernel or compat headers.

## Integration Points
The CRUSH mapper calls these functions for bucket permutations, list/tree/straw/straw2 choices, and out-weight probability checks. Output must match user-space Ceph CRUSH exactly.

## Risks
Placement compatibility is extremely sensitive to arithmetic changes. Unknown hash types returning zero can bias placement if decode validation fails elsewhere. All operations rely on 32-bit wraparound behavior.

## Test/Build Signals
Builds as `crush/hash.o`. Required tests are hash-vector comparisons for every arity and placement-vector comparisons through mapper code on different architectures.
