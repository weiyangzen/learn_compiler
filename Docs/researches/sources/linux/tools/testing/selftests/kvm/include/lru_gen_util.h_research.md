# Research: sources/linux/tools/testing/selftests/kvm/include/lru_gen_util.h

## Purpose
Declares helpers for tests that interact with Linux multi-generational LRU debugfs and sysfs state.

## Important APIs/data structures
`MAX_NR_GENS`, `MAX_NR_NODES`, debugfs/sysfs paths, `struct generation_stats`, `struct node_stats`, `struct memcg_stats`, and functions for reading, summing, aging, finding generations, and checking usability.

## Control flow
Tests check `lru_gen_usable()`, read stats for a memcg, optionally trigger aging, then compare aggregate anonymous/file page counts by generation and node.

## Dependencies
Includes standard integer/limit/stdlib headers and `test_util.h` for assertions and helpers.

## Integration points
Used by KVM memory tests that need to correlate guest memory behavior with host LRU generation accounting.

## Risks
Debugfs format and node limits are external dependencies. The fixed maximum node count may not cover large NUMA systems.

## Test/build signals
Runtime skips or failures are expected when LRU_GEN is disabled, debugfs is unavailable, or required sysfs flags are absent.
