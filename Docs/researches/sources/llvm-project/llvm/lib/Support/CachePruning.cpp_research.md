# Research: sources/llvm-project/llvm/lib/Support/CachePruning.cpp

Source group: `group-006385-95b9accc4521`
Grouped report: `Docs/researches/groups/group-006385-95b9accc4521_research.md`

## `sources/llvm-project/llvm/lib/Support/CachePruning.cpp`
- Purpose: parses cache-pruning policies and prunes cache directories by age, size, and file count using LRU-ish last-access ordering.
- Important symbols/config: `parseDuration`, `parseCachePruningPolicy`, `pruneCache`; policy keys are `prune_interval`, `prune_after`, `cache_size`, `cache_size_bytes`, `cache_size_files`. Uses `llvmcache.timestamp` to rate-limit pruning.
- Dependencies: filesystem/path APIs, `WithColor` warnings, `MemoryBuffer` list from current link job, debug logging.
- Integration role: backing implementation for ThinLTO/local cache maintenance.
- Risks: pruning only considers filenames starting with `llvmcache-` or `Thin-`, so wrong naming skips cleanup. Timestamp writes ignore errors, atime-based expiration can be unreliable on some mounts, and file removals ignore remove failures.
- Study notes: pruning happens in phases: validate directory, rate-limit via timestamp, delete expired files immediately, then optionally prune by file count and/or total size based on oldest access time first.
