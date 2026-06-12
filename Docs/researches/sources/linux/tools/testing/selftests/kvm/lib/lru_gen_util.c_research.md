# Research: sources/linux/tools/testing/selftests/kvm/lib/lru_gen_util.c

## Purpose
This file provides helper routines for KVM selftests that interact with Linux multigenerational LRU debugfs state. It parses memcg generation statistics, sums pages by generation, triggers aging, locates generations with enough pages, and checks whether lru_gen is usable.

## Important APIs/data structures
`struct memcg_stats_parse_context` tracks parser state, current node, target memcg name, and next handler. Internal parser handlers are `memcg_stats_handle_searching()`, `memcg_stats_handle_in_memcg()`, and `memcg_stats_handle_in_node()`. Public APIs include `lru_gen_read_memcg_stats()`, `lru_gen_sum_memcg_stats_for_gen()`, `lru_gen_sum_memcg_stats()`, `lru_gen_do_aging()`, `lru_gen_find_generation()`, and `lru_gen_usable()`.

## Control flow
Parsing starts by searching for a `memcg` line matching the target name, then consumes node sections and generation lines into `struct memcg_stats`. The parser can decline to consume a line when a new section begins so the previous-level handler processes it. Aging first reads current stats, finds the max generation per node, writes a debugfs aging command for each node, and rereads stats. Usability checks enabled feature bits and verifies debugfs can be opened read/write.

## Dependencies
The file depends on `lru_gen_util.h`, debugfs/sysfs paths such as `LRU_GEN_DEBUGFS` and `LRU_GEN_ENABLED_PATH`, libc file parsing, `strtok_r`, `getline`, `asprintf`, and KVM selftest assertions.

## Integration points
KVM memory-management tests can use these helpers to coordinate page aging and validate page placement in lru_gen generations, especially when comparing KVM page-table scanning behavior.

## Risks
The parser assumes a specific debugfs text format. `ctx->name` comparison skips a leading character in the parsed memcg path, so mount/path formatting matters. Aging writes to debugfs and requires privileges plus enabled `LRU_GEN_MM_WALK`.

## Test/build signals
`lru_gen_usable()` prints actionable messages when feature bits or debugfs access are missing. Runtime parser failures produce assertions for malformed lines, missing memcg, too many nodes, or too many generation entries.
