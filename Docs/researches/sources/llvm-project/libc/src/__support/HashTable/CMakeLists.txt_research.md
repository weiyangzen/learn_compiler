# Research: sources/llvm-project/libc/src/__support/HashTable/CMakeLists.txt

## Purpose
Defines header-library targets for libc hash table support: bitmask backend, table implementation, and randomness seeding.

## Important APIs/Data Structures
Targets are `bitmask`, `table`, and `randomness`. The build enables `EXPLICIT_SIMD_OPT` for bitmask and conditionally defines `LIBC_HASHTABLE_USE_GETRANDOM` if `getrandom` is part of the target entrypoint list.

## Control Flow
CMake creates the bitmask target, checks `TARGET_ENTRYPOINT_NAME_LIST` for `getrandom`, adds extra randomness dependencies and compile flags if found, then declares table and randomness header libraries.

## Dependencies
Dependencies include stdint proxy, `ENTRY` type, bit/new/hash/memory-size helpers, string comparison utilities, common macros, CPU feature properties, and optionally Linux getrandom syscall wrappers and errno macros.

## Integration Points
Search table APIs such as `hsearch` can depend on these header libraries for storage, probing, and randomized hashing.

## Risks
Randomness only uses getrandom when the entrypoint list includes it, so build configuration affects entropy quality. SIMD selection depends on compile flags and CPU feature macros.

## Test/Build Signals
Build tests should verify generic and SSE2 bitmask variants, randomness with and without getrandom, and target dependency correctness for hsearch-like entrypoints.
