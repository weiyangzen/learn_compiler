# Research: sources/llvm-project/llvm/lib/Support/Caching.cpp

Source group: `group-006385-95b9accc4521`
Grouped report: `Docs/researches/groups/group-006385-95b9accc4521_research.md`

## `sources/llvm-project/llvm/lib/Support/Caching.cpp`
- Purpose: implements `localCache`, a file-backed cache wrapper that handles lookup, miss creation, and final commit.
- Important symbols/config: returns `Expected<FileCache>` whose callable first probes `llvmcache-<Key>`, then on miss returns an `AddStreamFn` creating a temp file named `<TempFilePrefix>-%%%%%%.tmp.o`. Internal `CacheStream` overrides `commit()`.
- Dependencies: filesystem, temp files, `MemoryBuffer`, `raw_fd_ostream`, `CachedFileStream`, and caller-provided `AddBuffer`.
- Integration role: convenience layer used by codegen/link flows that want persistent object caching without hand-rolling filesystem logic.
- Risks: Windows rename may fail with `permission_denied`; code handles that by copying the just-written buffer instead of using the destination file. Partial failures after data generation still leave temp-file lifecycle complexity. No pruning is done here; that is a separate concern.
- Study notes: cache hits open with `OF_UpdateAtime`, which feeds the pruning heuristics in `CachePruning.cpp`.
