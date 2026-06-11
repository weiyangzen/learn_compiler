# Research: sources/llvm-project/llvm/lib/CAS/BuiltinUnifiedCASDatabases.cpp

Source group: `group-006267-c8e06fb66885`
Grouped report: `Docs/researches/groups/group-006267-c8e06fb66885_research.md`

## `sources/llvm-project/llvm/lib/CAS/BuiltinUnifiedCASDatabases.cpp`
- Purpose: convenience wrappers for opening paired on-disk object store and action cache backed by one `UnifiedOnDiskCache`, plus conditional validation entrypoint.
- Important symbols: `createOnDiskUnifiedCASDatabases()` and `validateOnDiskUnifiedCASDatabasesIfNeeded()`.
- Dependencies/integration: constructs builtin object and action cache adapters from a shared `UnifiedOnDiskCache`; validation delegates to `UnifiedOnDiskCache::validateIfNeeded()` with builtin hash parameters.
- Risks: all behavior behind validation/open is conditional on `LLVM_ENABLE_ONDISK_CAS`; otherwise callers get explicit unsupported errors.
- Study notes: this is composition code, not storage logic.
