# Research: sources/llvm-project/llvm/lib/Support/StringMap.cpp

Source group: `group-006389-6ea5993a0c73`
Grouped report: `Docs/researches/groups/group-006389-6ea5993a0c73_research.md`

## `sources/llvm-project/llvm/lib/Support/StringMap.cpp`
- Backend for `StringMap`, using open addressing with a bucket array plus a parallel stored-hash array allocated in one block.
- Key logic is `hash` (`xxh3_64bits`), `LookupBucketFor`, `FindKey`, `RemoveKey`, and `RehashTable`; growth targets keep load below 3/4 and may also rehash to clean tombstones.
- Risks/study notes: table layout is non-obvious because `createTable` allocates buckets, a sentinel bucket, and hash storage together; reverse-iteration support flips stored hashes with bitwise `~`, which is part of iterator-order behavior.
