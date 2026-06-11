# Research: sources/llvm-project/llvm/include/llvm/ADT/ConcurrentHashtable.h

Source group: `group-006151-a201c39401f3`
Grouped report: `Docs/researches/groups/group-006151-a201c39401f3_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/ConcurrentHashtable.h`
Purpose: resizable concurrent hash table for uniquing aggregate objects by hash, with concurrent insertion guarded per bucket. Main pieces are `ConcurrentHashTableInfoByPtr`, `ConcurrentHashTableByPtr`, per-bucket open-addressing arrays for `Hashes` and `Entries`, dynamic bucket rehashing, and `insert()` returning `{KeyDataTy*, inserted}`; it depends on `xxhash`, `DenseMap` for stats, `parallel` thread-count strategy, threading config, and an external thread-safe allocator, integrating as a shared dedup structure. Risks/study notes: only insertion is supported, hash state stores truncated “extended hash bits”, load-factor-triggered growth happens bucket-locally under a mutex, and failure mode at `MaxBucketSize` is fatal rather than recoverable.
