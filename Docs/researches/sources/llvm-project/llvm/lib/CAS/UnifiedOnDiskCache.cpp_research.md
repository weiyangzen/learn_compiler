# Research: sources/llvm-project/llvm/lib/CAS/UnifiedOnDiskCache.cpp

Source group: `group-006268-2def6c5f0b20`
Grouped report: `Docs/researches/groups/group-006268-2def6c5f0b20_research.md`

## `sources/llvm-project/llvm/lib/CAS/UnifiedOnDiskCache.cpp`
Wraps `OnDiskGraphDB` and `OnDiskKeyValueDB` into a chained two-directory cache (`primary` plus `upstream`) under versioned subdirectories `v1.N`, with shared/exclusive lock coordination, size-limit rollover, garbage collection, validation-once-per-boot, and corruption recovery by renaming directories to `corrupt.*`. Important integration points are `faultInFromUpstreamKV` (translates upstream `ObjectID` into primary graph IDs), `validateIfNeeded`, `open`, `close`, and directory helpers like `getAllDBDirs`; dependencies are filesystem, file locking, `OnDiskCASLogger`, and optionally an external `llvm-cas` validator process. Risks/study notes: growth is intentionally unbounded while any shared lock is held, version bumps have explicit FIXME cleanup gaps, recovery requires exclusive access and may fail if the CAS is in use, and the boot-time validation file is a correctness hinge.
